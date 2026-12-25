---
title: Upgrade
date: 2026-12-25 09:54:53
tags: 
categories: 
---


💠

- 1. [JDK升级](#jdk升级)
- 2. [8 升 17](#8-升-17)

💠 2026-12-25 09:54:53
****************************************
# JDK升级

# 8 升 17

**Spring Boot 2.7.18 官方原生支持 JDK 17，代码层面几乎不需要改动（不涉及** `javax.*` 改 `jakarta.*`），但不能做到“零配置直接切换”，必须处理好 4 个兼容性坑点才能平滑上线。**

Spring Boot 2.7 是官方专门为过渡设计的版本，它既兼容 JDK 8，也全面支持 JDK 17，同时依然停留在 Java EE（`javax.*`）命名空间，所以**不用像升 Spring Boot 3 那样大改业务代码**。

不过直接把基础镜像换成 JDK 17 后，大概率会在启动或运行时遇到以下 4 个问题：

> 1. 强封装反射报错（最常见，必改 JVM 参数）

JDK 17 默认开启了严格的模块化强封装（JEP 403），老版本的序列化框架（Kryo、Hessian、旧版 Fastjson/Jackson）、Cglib 动态代理、Lombok 或部分老 SDK 在反射调用 `java.base` 内部类时会直接抛出 `InaccessibleObjectException`。

**解决办法**：在启动命令里加上常用的模块开放参数：

```
--add-opens java.base/java.lang=ALL-UNNAMED \
--add-opens java.base/java.lang.reflect=ALL-UNNAMED \
--add-opens java.base/java.util=ALL-UNNAMED \
--add-opens java.base/java.io=ALL-UNNAMED \
--add-opens java.base/java.net=ALL-UNNAMED \
--add-opens java.base/java.nio=ALL-UNNAMED \
--add-opens java.base/sun.nio.ch=ALL-UNNAMED
```

> 2. JVM GC 日志参数语法变更（必须修改，否则直接启动失败）

JDK 9 开始废除了你之前用的 `-XX:+PrintGCDetails`、`-XX:+PrintGCDateStamps`、`-Xloggc:...` 等参数，直接用会报错 `Unrecognized VM option` 导致容器起不来。

**解决办法**：替换为统一日志框架（Xlog）写法，例如：

```
-Xlog:gc*:file=/opt/logs/gc_%t_%p.log:time,uptime,level,tags:filecount=5,filesize=50M
```


*(而且好消息是：在 JDK 17 下，你前面担心的 `G1` 单线程 Full GC 已经变成多线程并行了，可以放心继续用 `-XX:+UseG1GC`。)*

> 3. 第三方依赖与编译工具兼容检查

- **Lombok**：如果项目用了 Lombok，确保版本在 **`1.18.22` 及以上**（建议直接升到 `1.18.30+`），老版本 Lombok 在 JDK 17 编译时会直接报错 `IllegalAccessError`。
- **字节码增强库**：检查是否引入了老版本的 `cglib`、`javassist`、`byte-buddy`、`asm`（常见于老版 MyBatis Plus、PageHelper、Dubbo 或 APM 探针），需要确保它们支持 JDK 17 字节码（class file version 61）。
- **外部 APM Agent**：如果容器挂载了 SkyWalking、Pinpoint、Arthas 或阿里云 ARMS 探针，**务必同步升级探针版本**，老探针挂载到 JDK 17 上极易导致启动崩溃。

> 4. JDK 8 遗留移除了的 API

JDK 11 已经移除了 `javax.xml.bind`（JAXB）、`javax.activation`、`sun.misc.BASE64Encoder` 等内部包。如果你的业务代码或老三方 SDK 里用到了它们（比如某些老微信/支付宝支付 SDK 或 XML 解析），需要显式在 `pom.xml` 补齐 `jakarta.xml.bind-api` 和 `jaxb-runtime` 依赖。

---

推荐的升级验证步骤

1. **先改运行时，不急着改编译目标**：保持 Maven 的 `<java.version>1.8</java.version>` 不变（JDK 17 完美运行 JDK 8 编译出来的 Jar 包），先只把本地和 Docker 镜像换成 `bellsoft/liberica-openjdk-debian:17` 跑起来，验证所有接口与定时任务。
2. **跑通后再改编译版本**：确认线上稳定后，再把 `pom.xml` 的编译版本切到 `17`，享受 `Record`、文本块（Text Blocks）、`switch` 表达式等新语法。

如果你准备动手测试，可以把你的 **`pom.xml` 核心依赖片段**（或启动后遇到的报错堆栈）发给我，我帮你排查是否有不兼容 JDK 17 的老组件或探针。