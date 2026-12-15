# 搜索

[从零开始构建全文搜索引擎](https://mojotv.cn/go/golang-full-text-search-enginec)

> [typesense](https://github.com/typesense/typesense)
> [zincsearch](https://zincsearch-docs.zinc.dev/)  
> [opensearch-project/OpenSearch: 🔎 Open source distributed and RESTful search engine.](https://github.com/opensearch-project/OpenSearch)  

## 开源项目

| 项目 | 语言 | 许可 | 定位 | 维护状态 |
|---|---|---|---|---|
| [Elasticsearch](https://github.com/elastic/elasticsearch) | Java | SSPL / ELv2 / AGPL v3 | 功能最全的分布式搜索，生态最成熟 | 活跃 |
| [OpenSearch](https://github.com/opensearch-project/OpenSearch) | Java | Apache-2.0 | ES 7.10 的 Apache 分支，向量检索三引擎可选 | 活跃 |
| [Apache Solr](https://github.com/apache/solr) | Java | Apache-2.0 | Lucene 家族生产历史最长，分面/高亮/Tika 齐全 | 活跃 |
| [Meilisearch](https://github.com/meilisearch/meilisearch) | Rust | MIT（企业版部分 BUSL-1.1） | 开箱即用，拼写容错强，内存占用低 | 活跃 |
| [Typesense](https://github.com/typesense/typesense) | C++ | GPL-3.0 | 内存倒排 + RocksDB，内置 HNSW 与 Raft 集群 | 活跃 |
| [Manticore Search](https://github.com/manticoresoftware/manticoresearch) | C++ | GPL-2.0 | SQL 原生（MySQL 协议），全文+向量混合检索质量领先 | 活跃 |
| [Vespa](https://github.com/vespa-engine/vespa) | Java/C++ | Apache-2.0 | 搜索+排序+推理一体化，BM25/稠密/稀疏/ColBERT 全支持 | 活跃 |
| [Tantivy](https://github.com/quickwit-oss/tantivy) | Rust | MIT / Apache-2.0 | 嵌入式全文检索库，Lucene 的 Rust 替代 | 活跃 |
| [Quickwit](https://github.com/quickwit-oss/quickwit) | Rust | AGPL-3.0 | 基于 Tantivy 的分布式日志/可观测性搜索 | 活跃 |
| [ZincSearch](https://github.com/zincsearch/zincsearch) | Go | Apache-2.0 | 轻量日志搜索，**仓库已归档，仅适合日志场景** | 已归档 |
| [Easysearch](https://github.com/infinilabs/easysearch) | Java | 需确认 | 国产化替代，API 兼容 ES，内置中文分词 | 活跃 |

> 注：ZincSearch 已归档（只读），开发重心转向 OpenObserve；缺少拼写容错、分面与相关性调优，**不适合产品搜索或 RAG 全文检索**。

## 选型决策

| 场景 | 首选 | 备选 | 关键考量 |
|---|---|---|---|
| **大规模索引（5000 万+）、中文分词** | Elasticsearch | OpenSearch | IK 分词成熟；支持复杂查询，换 Meilisearch 省不了资源，反而引入分片与迁移风险
| **RAG 混合检索，质量优先** | Manticore / Vespa | OpenSearch | Manticore 基准质量领先且轻量；Vespa 上限最高但运维重 |
| **快速上线，团队无搜索运维** | Meilisearch | Typesense | 两者都开箱即用；Meilisearch MIT 许可更宽松，Typesense 集群更成熟 |
| **需要 Apache-2.0 合规** | OpenSearch | Solr | OpenSearch 是 ES 7.10 的 Apache 分支，向量检索有三引擎可选 |
| **已深度使用 ES 生态** | Elasticsearch | — | 接受 SSPL/ELv2 许可，或评估 AGPL v3 |
| **嵌入式/自建检索服务** | Tantivy | Lucene | Tantivy Rust 原生，性能优于 Lucene；Lucene Java 生态更成熟 |
| **日志/可观测性为主** | Quickwit | OpenObserve | 轻量、低成本，但非通用 RAG 检索 |

> Tips: 
>> pubmed 网站的搜索也是基于ES，二开扩展的。

************************

> **如果团队有搜索引擎调优能力，且检索质量是首要指标**：优先评估 **Manticore Search**。

它在公开基准中的全文和混合检索质量领先，且部署轻量（容器待机内存不到 200MB）,但是数据量上来后复杂度和稳定性还不如ES。

- 中文分词：有方案，但不如 IK 成熟
    - Manticore 支持中文，但路径和 ES 不同。它提供 ICU 和 Jieba 两种精确分词方案，官方文档称“比 ngram 更准确”。Jieba 还支持用户自定义词典（`jieba_user_dict_path`），理论上可以补充医疗术语。
    - 但问题在于：**IK 分词器在中文搜索社区经过多年实战验证，词库和调优经验丰富**。Manticore 的 Jieba 集成需要额外安装 `manticore-language-packs` 包，生态成熟度和社区可参考案例远不如 IK。

- 分布式扩展：有自动分片，但成熟度存疑
    - Manticore 确实有分布式能力。传统方式是**手动分区**：在不同服务器部署多个实例，手动分配数据，配置分布式表来路由查询。较新版本（27.1.5+）引入了**自动分片和复制**，支持声明分片数和副本因子，由系统负责放置和均衡。
    - 但对比 ES：ES 的分片、副本、集群协调是经过大规模生产验证的核心能力，云托管服务直接提供。Manticore 的自动分片是相对较新的功能，公开的大规模生产案例远少于 ES。假如一份 5000 万条、100G 的数据量，虽然不算极端，但迁移到一个分布式成熟度未经充分验证的引擎上，风险需要评估。

- 磁盘读取：比 ES 更“吃 IO”
    - 一份 2026 年的公开基准测试显示，在相同的磁盘向量搜索场景下，**Manticore 的磁盘读取量明显高于 Elasticsearch**：Manticore 每节点约 44–45 MB/s，ES 仅 5.8 MB/s；每查询读取量 Manticore 约 0.28 MB，ES 约 0.06 MB。
    - 虽然这个基准测的是向量搜索而非纯全文检索，但它反映了两个引擎在存储布局和缓存利用上的设计差异。如果你们的 ES 目前跑在云厂商的存储上，IO 性能由云服务保障；换到 Manticore 后，如果磁盘 IO 成为瓶颈，延迟表现可能不如预期。

- 运维成熟度不足
    - Manticore 没有同等成熟的托管服务生态（至少在国内云厂商中不像 ES/OpenSearch 那样普遍）。迁移意味着你们需要自己部署、监控、调优、处理故障。分片表需要手动配置副本因子（`rf`），`rf='1'` 没有容错能力，生产环境通常需要 `rf='2'` 以上，存储开销翻倍。

- 写入速度：大规模批量导入可能较慢
    - Manticore 官方博客的测试显示，1000 万行 nginx 日志通过常规 `/bulk` 导入需要 254 秒，使用 `bulk_import` 模式降到 164 秒，开 8 个 indexer 进程可进一步降到 71 秒。但这个速度是在单机 6 核/16GB 环境下测的。5000 万条数据的初始导入和后续增量同步，需要实际测试才能确认是否满足业务诉求。

> **如果团队人手有限，希望快速上线且维护成本最低**：选择 **Meilisearch**。

它的零配置特性和低内存占用意味着你可以用一台普通服务器就跑起来，把精力留给医疗数据的清洗、标注和 RAG 链路的其他环节。代价是接受它在复杂查询和大规模语料下的质量上限.

但是 数据量上来，检索情况复杂时 Meilisearch 有诸多限制：
- **数据规模超出 Meilisearch 舒适区**：约 1000 万文档被视为单实例合理上限；超过后需要分片设计，而 Meilisearch 不支持真正的分布式水平扩展，运维复杂度反而上升。
- **内存是硬约束**：Meilisearch 低延迟依赖内存映射索引，稳态内存占用会向磁盘索引大小逼近。100G 索引在 Meilisearch 上运行时内存需求可能接近甚至超过 100G，内存不足导致索引页换出时延迟从毫秒级断崖式跳到秒级。ES 的分片架构允许用多节点分摊，Meilisearch 单实例内存天花板更硬。
- **中文分词**：IK 分词器在中文全文检索场景经过大量实践验证。Meilisearch 内置中文分词基于 jieba（charabia），实测效果不如 IK 细致，且自定义分词能力弱，不能像 ES 那样灵活组合 analyzer、filter、tokenizer。改进版本需重新索引全部数据才能生效。


> **如果检索逻辑复杂（多字段过滤+聚合+全文），且有专职运维**：**Elasticsearch** 

仍是稳妥选择。但需要提前规划好分片策略、JVM 调优和索引刷新策略，并评估是否需要为 RRF 混合检索付费。

> **若已在用 PostgreSQL 且数据量在数百万级**：可先评估 PG 全文检索 + `pg_jieba` 方案

检索延迟可稳定在几十毫秒，无需额外部署独立系统，综合成本最低。适合检索需求相对简单、不想增加运维组件的场景。

> **无论选哪个，医疗场景下有两件事比引擎选型更重要**：
1. **中文分词词库**：医疗术语（疾病名、药品名、检查项目）的切分准确度直接决定召回率。默认分词器几乎必然切错专业词汇（疾病名、药品名、检查项目），必须投入精力整理自定义词库。
2. **数据同步链路**：检索索引是派生数据，必须与业务主库（如 PostgreSQL）保持可靠同步。搜索搜到已删除的旧数据或搜不到刚录入的新数据，在医疗场景中可能造成严重后果。


## 许可速查

| 项目 | 许可 | OSI 认可 |
|---|---|---|
| Elasticsearch | SSPL v1 / ELv2 / AGPL v3 | 否（SSPL/ELv2） |
| OpenSearch | Apache-2.0 | 是 |
| Solr | Apache-2.0 | 是 |
| Meilisearch | MIT（企业版部分 BUSL-1.1） | 是 |
| Typesense | GPL-3.0 | 是 |
| Manticore | GPL-2.0 | 是 |
| Tantivy | MIT / Apache-2.0 | 是 |
| Quickwit | AGPL-3.0 | 是 |
| Vespa | Apache-2.0 | 是 |

> 若组织政策禁止 AGPL 或 SSPL，**OpenSearch、Solr、Meilisearch、Typesense、Manticore、Tantivy** 是安全选项。


## RRF

| 项目     | 说明                                    |
| ------ | ------------------------------------- |
| **全称** | Reciprocal Rank Fusion（倒数排名融合）        |
| **作用** | **把多个检索结果（向量 + 关键词 + 结构化）融合成一个排序列表**  |
| **公式** | `score = Σ(1 / (k + rank_i))`，k 常取 60 |
| **优势** | 无需训练、对结果分布不敏感、**比加权融合更鲁棒**            |
| **场景** | **RAG 混合检索**：向量语义 + BM25 关键词 + 过滤条件   |

示例：同一查询，向量检索返回 [A, B, C]，BM25 返回 [B, A, D]  → RRF 融合后排序：[B, A, C, D]，取各自优势，去重归一。

