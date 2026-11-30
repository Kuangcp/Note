---
title: AgentObservability
date: 2026-06-08 00:25:30
tags: 
categories: 
---

💠

- 1. [Agent 观测](#agent-观测)
    - 1.1. [Langsmith](#langsmith)
    - 1.2. [Langfuse](#langfuse)
        - 1.2.1. [Langfuse-评测](#langfuse-评测)
        - 1.2.2. [部署](#部署)
    - 1.3. [Opik](#opik)
    - 1.4. [Phoenix](#phoenix)
    - 1.5. [Laminar](#laminar)
    - 1.6. [Helicone](#helicone)
    - 1.7. [Coze](#coze)

💠 2026-11-30 17:32:52
****************************************
# Agent 观测

> [open-telemetry/semantic-conventions-genai](https://github.com/open-telemetry/semantic-conventions-genai)  

开源选择： Langfuse，Opik， Phoenix

如果想要完善的更高的数据量的分析系统，采用Langfuse，如果早期阶段，使用 Phoenix 会更轻量。  
但是，即使都是基于OTel协议接入，但是为了适配对应的监控系统的UI数据展示，会需要一些特定的tag做适配（点名Langfuse），所以可能是有对接成本的，并不是无缝切换观测系统

> 为什么不用 传统APM？
- 只能看到一段纯文本 Span 耗时，无法优雅地展示大模型多轮对话 以及模型参数。
- 没有 User Session 数据聚合

## Langsmith
> [LangSmith: AI Agent & LLM Observability and Evals Platform](https://www.langchain.com/langsmith-platform)  

LangChain 生态最佳搭配， 但是只有商业版本

## Langfuse
> [langfuse/langfuse](https://github.com/langfuse/langfuse)  

- 功能： 提示词管理，监控，评估评测，Playground
- 架构： TypeScript Next.js， ZK+CK，MinIO，PG，Redis, Langfuse Worker和Web

支撑每天数百万级 Trace 的高并发场景。 但是需要避免无意义的小trace，例如服务的健康检查ping。浪费磁盘

`V4`
- [Migrate Langfuse v3 to v4 (self-hosted) - Langfuse](https://langfuse.com/self-hosting/upgrade/upgrade-guides/upgrade-v3-to-v4#evaluations)  
- 架构调整，使用 "Observations-first" 数据模型。 中间件 PG，CK，Redis 都有大版本的升级。
    - 查询与看板性能跃升（10 倍以上）。v3 时代查询 Trace 需要对 ClickHouse 中的 traces 和 observations 表做实时 JOIN 和去重；v4 改为宽表、不可变（Append-only）的单一 Observations 模型，大数据量下的列表加载从秒级降至毫秒级。
    - 解锁自托管专属的高级检索与告警。v4 为开源自托管版本开放了基于 ClickHouse 的 Input / Output / Metadata 全文检索、统一过滤搜索栏、以及针对特定指标（如异常耗时、成本或评分波动）的原生告警（Alerts）功能。
    - 内置 AI Gateway 与 Skill 管理。v4.88 已经集成了成熟的内置 AI Gateway（支持统一模型路由、预算上限控制、敏感信息脱敏护栏）以及面向 Agent 的 Skill 版本管理与追踪能力。
    - 全面增强的 Agent 观测与评估视图。重绘了长链路 Agent Trace 视图和连续对话 Session 视图，新增对 MCP（Model Context Protocol）Span 的原生记录，同时支持历史数据回填评估以及自定义 HTTP 代码评估器执行器。


### Langfuse-评测
Langfuse 已经不仅仅是一个监控（Tracing）平台，它在 LLM 评测（Evaluation） 领域的功能闭环度非常高。

- 提示词实时微调与对比（Playground）
- 离线黄金数据集评测（Datasets）
- 全自动线上裁判（LLM-as-a-Judge / Scores）

### 部署
需要配置TTL，避免磁盘占用无意义膨胀，这些清理不会丢Langfuse已trace进ck的数据。

```sql
-- 1. 清空最大的几个日志表（安全，只是日志）
TRUNCATE TABLE system.text_log;
TRUNCATE TABLE system.trace_log;
TRUNCATE TABLE system.opentelemetry_span_log;
TRUNCATE TABLE system.query_log;
TRUNCATE TABLE system.part_log;
TRUNCATE TABLE system.metric_log;
TRUNCATE TABLE system.asynchronous_metric_log;
TRUNCATE TABLE system.processors_profile_log;

-- 建议先执行这些（按你实际存在的表来）
ALTER TABLE system.text_log MODIFY TTL event_date + INTERVAL 7 DAY DELETE;
ALTER TABLE system.trace_log MODIFY TTL event_date + INTERVAL 7 DAY DELETE;
ALTER TABLE system.opentelemetry_span_log MODIFY TTL finish_date + INTERVAL 7 DAY DELETE;
ALTER TABLE system.processors_profile_log MODIFY TTL event_date + INTERVAL 7 DAY DELETE;
```

minio 存的是otel上报的原始请求数据，清理的影响就是没法数据恢复，但是ck已经有加工过的数据了

```sh
mc alias set myminio http://localhost:9000 minio miniosecret

mc ilm rule add myminio/langfuse \
  --prefix "events/otel/" \
  --expire-days 90

# 查看桶上已有的生命周期规则
mc ilm rule ls myminio/langfuse

# 清理已有数据
mc rm --recursive --force --older-than 90d myminio/langfuse/events/otel/

```

## Opik
> [Quickstart | Opik Documentation | Opik Documentation](https://www.comet.com/docs/opik/quickstart/?from=llm&utm_source=opik&utm_medium=github&utm_content=quickstart_link&utm_campaign=opik)  
> [Github comet-ml/opik](https://github.com/comet-ml/opik)  

- 功能： 监控，自动化大模型评测 适合CI/CD
- 架构： 相较于Langfuse 采用 Java，ZK+CK，MinIO，Redis，MySQL，Jaeger。


## Phoenix
> [Phoenix - Arize AI](https://arize.com/phoenix/)  

- 功能： 
- 架构： Python， Pg

开源版架构简单， 开发调试时主打好部署、好上手，底层用 PG，但是生产使用时这个优点就成了缺点了，PG行存储在这种大文本的OLAP场景是不适合的  
企业版的 Arize AX：专为海量高并发设计，底层完全不用 PG，而是跑在他们自研的 adb（一种基于对象存储、高性能、专门应对数万亿 AI 事件的分布式 OLAP 数据库）之上。也就是说，当你的企业规模大到 PG 撑不住时，*官方的潜台词是：“请购买我们的企业版服务（或转向复杂的微服务集群）”。*  

> Tips
- 镜像tag中有 debug 的才有基础的shell环境，普通版本号的是基于 scratch。
- 采集端配置 otel Endpoint时，注意是 `http://127.0.0.1:6006/v1/traces` 不要被 [Spring AI Tracing - Phoenix](https://arize.com/docs/phoenix/integrations/java/springai/springai-tracing) 误导


## Laminar 
> [Laminar - Open-source observability for AI agents](https://laminar.sh/)  

只支持 TypeScript Python 生态

## Helicone
> [Helicone / AI Gateway & LLM Observability](https://www.helicone.ai/)  

## Coze
> [数据上报概述 - 文档 - 扣子罗盘](https://loop.coze.cn/open/docs/cozeloop/trace_integrate)  

从DockerCompose可以推测出这个开源版本是基于 Redis+MySQL+ClickHouse+MinIO+RocketMQ 实现的， 同样的CK是单节点。  
但是开源版不支持OTel上报。

