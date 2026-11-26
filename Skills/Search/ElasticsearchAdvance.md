---
title: ElasticsearchAdvance
date: 2024-05-03 12:21:37
tags: 
categories: 
---

💠

- 1. [Elasticsearch](#elasticsearch)
    - 1.1. [设计](#设计)
        - 1.1.1. [更新 update](#更新-update)
    - 1.2. [异常处理](#异常处理)
        - 1.2.1. [写入延迟](#写入延迟)
- 2. [最佳实践](#最佳实践)
    - 2.1. [优化写入](#优化写入)
    - 2.2. [查询](#查询)

💠 2026-05-23 20:58:56
****************************************
# Elasticsearch
[Elasticsearch Best Practice Architecture](https://www.elastic.co/cn/pdf/architecture-best-practices.pdf)

> [Elasticsearch cluster load balancing best practices](https://stackoverflow.com/questions/66098115/elasticsearch-cluster-load-balancing-best-practices)  

## 设计


[Circuit breaker settings](https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/circuit-breaker-settings)


### 更新 update

ES 的 update 在底层就是 “先标记旧文档为已删除，再写入新文档”

在 bulk 里做的是 update，相当于对同一条 doc 重新索引一次；ES 会：
   把旧版本文档的 _id 标记为 逻辑删除（在 .del 文件里打标）
   立即写入一条 新版本文档（_version + 1）
   因此 doc.deleted 计数会增加，但 文档总数（total.docs.count）不会下降，因为你只是“换了一条新记录”，并没有真正减少数据

## 异常处理

> [Elasticsearch Service 集群熔断问题如何解决](https://cloud.tencent.com/document/product/845/56272) 
> [记录在使用ES的过程中Data too large的实战排错处理方式ESJVM使用率高，ES fielddata lim - 掘金](https://juejin.cn/post/7092633680706813959)  

### 写入延迟

延迟型 bulk（bulk 请求 RT 飙高、队列积压但 CPU 并不爆满）90% 都是“**磁盘 I/O 被写放大**”导致的，剩下 10% 是“**过多小段 segment 合并**”或“**热点 shard 分布不均**”。

---

1. 最大元凶：磁盘写放大（Write Amplification）  
   - **大字段 + 高频更新** → 一条 5 KB 文档实际产生 32 KB（16 KB×2）溢出页 + 16 KB translog → 磁盘写带宽被吃满，iowait 飙高；  
   - **机械盘 or 云盘 IOPS 上限低** → util% 未到 100%，但 **iowait > 30 ms** 就能把 bulk RT 从 50 ms 拉到 1 s+；  
   - **验证**：`iostat -x 1` 看 `await`/`svctm`，若 `await > svctm × 3` 即为 I/O 排队 。

2. 第二元凶：segment 合并风暴  
   - `refresh_interval` 过短（1s）+ 小 bulk（<5 MB）→ 每秒产生大量 5-10 MB segment；  
   - 后台 **max_merge_count** 默认 3，合并速度跟不上生成速度 → 合并线程 CPU 占满，bulk 被 throttle（限流）。  
   - **观测**：`/_cat/thread_pool/force_merge?v` 出现 `active=3 queue>0`，同时 `indexing.throttle_time_in_millis` 突增 。

3. 第三元凶：热点 shard / 超大 shard  
   - 单个 shard > 50 GB 且 **routing=`_id`** → 所有 bulk 都落到同一节点，该节点磁盘队列先满 → 集群整体 bulk latency 被“最慢节点”拖高；  
   - **观测**：`/_cat/shards` 看同一 node 上该索引 shard 体积，若比其他节点大 5× 以上即为热点 。

4. 网络/小包拆包（云环境常见）  
   - bulk 请求 < 1 MB、但 qps 极高 → 16 KB 小包拆片 + TCP 头开销 → 网卡小包率 50k pps+，**网卡中断 CPU 占满**；  
   - **观测**：`sar -n DEV 1` 看 `rxpck/s` 与 `%soft`，若软中断 > 30% 即网络瓶颈 。

---

一句话速查表  
| 现象 | 优先敲的命令 | 红灯阈值 | 文献 |
|---|---|---|---|
| 磁盘写放大 | `iostat -x 1` | await > 30 ms 且 util% < 80% |  |
| 合并风暴 | `_cat/thread_pool/force_merge` | queue > 0 且 throttle_time 突增 |  |
| 热点 shard | `_cat/shards` | 单 shard > 50 GB 或同一 node 2× 体积 |  |
| 小包风暴 | `sar -n DEV 1` | rxpck/s > 50k 且 %soft > 30% |  |

************************

# 最佳实践

> [滴滴基于 ElasticSearch 的一站式搜索中台实践](https://www.infoq.cn/article/ug*cbrk9303MiNZPrSEO)  

## 优化写入
> [提升 Elasticsearch 写入速度的案例分享](https://www.infoq.cn/article/t7b52mbzxqkwrrdpVqD2)  

- 在 ES 生产调优中，决定 Batch 大小的黄金标准是：控制单次 Bulk 请求的体积在 5MB ～ 15MB 之间
- 更健康的做法是 保持较小的 Batch（如 200～500），配合 2～4 个并发线程轮询发送
- 大批量写入 场景
   - 设置副本为0写入后再调整副本避免资源竞争
   - 设置刷盘周期 refresh_interval 例如1h 或者 -1 直接关闭 （规避IO风暴，带来更高写入吞吐量，也代表更大内存压力和 Translog 膨胀，所以需要权衡利弊）  
      - 设置长达 1h 的 refresh_interval 确实能极大缓解 IO 风暴，但那通常是“离线数仓”或“大批量离线导入”的极端优化，并不适合“交互式搜索”场景。
      - Refresh: 将数据从 JVM 内存缓冲区（Indexing Buffer）写入操作系统的 Filesystem Cache（文件系统缓存），并生成新的 Lucene Segment。此时数据变得可被搜索（Near Real-Time），但尚未真正强制刷入物理磁盘
      - Flush： 将 Filesystem Cache 里的数据 fsync 到物理磁盘，并清空 Translog 的操作。
- 更新 场景
   - update要小batch， 新增场景下数据都是append，适合大batch
      - 因为update成本比create更高（局部更新（update）本质上包含读、合并、写三个重度操作）
   - refresh_interval 折中设为 30s 或 60s（既能大幅缓解 Segment 碎片与 Merge 风暴，又能保证数据在一分钟内可见）
   - ES 底层基于 Lucene，其文档（Segment）是不可变的，所以update成本大是因为即使只更新一个字段，整个文档也要拿出来重新索引和分词再入库。

不同场景的最佳实践建议

| 场景 | 推荐配置 | 理由 |
|---|---|---|
| 标准生产环境 | 1s (默认) | 兼顾实时性和性能。大部分搜索应用的首选。 |
| 高频写入/日志场景 | 30s 或 60s | 显著减少小段（Segment）合并压力，提升写入吞吐。 |
| 大批量数据初始化 | -1 (禁用) | 彻底关闭刷新，此时导入速度最快。导入完后再改回 1s。 |
| 调整索引结构时 | 1s 或 手动调 | 结构调整期间必须设短，否则你根本无法验证 Mapping 是否生效。 |

------------------------------
如何在“避免 IO 风暴”和“可见性”之间权衡？ 如果你担心 IO 风暴，可以采用 “动态调整法”：
> 方案 A：批量更新模式 (针对你现在的任务)

   1. 临时关掉: PUT /index/_settings { "refresh_interval": -1 }
   2. 暴力刷数: 执行你的 _update_by_query。此时没有 refresh 干扰，冲突会变少，IO 也稳定。
   3. 手动刷新: 执行 POST /index/_refresh。
   4. 恢复正常: 改回 1s。

> 方案 B：增加 Index Buffer (更专业的做法)

如果你想保留 1s 的实时性，又想抗住 IO 压力，不应该动 refresh_interval，而是去调 ES 集群的内存配置：

* 调大 indices.memory.index_buffer_size（默认是堆内存的 10%）。
* 这样内存能 hold 住更多数据，减少强制刷盘。

写入的bulk如果出现了高时延的情况，还可能拖慢查询的性能，因为写入线程池满了后会占用查询的线程（ES 8 默认 node.processors 共享），就可能导致查询请求排队从而导致 写入和查询 都出现高时延

## 查询
1. 在数据无变动的情况下 同一个DSL执行结果可能不一致，分布式查询机制导致
    - DSL中设置的timeout是单纯请求超时控制，设置了5S则意味着时间内查到多少算多少

提升性能：考虑增大副本数量，考虑降低分片数
查询时指定分片
开启查询缓存
监控和调整
预热数据

