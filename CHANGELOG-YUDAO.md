# 芋道兼容版变更日志

## 1.26.0-jdk8-preview-20261218

- 目标环境为 Spring Boot 2.7.18 和 JDK 8。
- JDK 8 兼容线全量回归（2026-12-18）覆盖 119 个模块，分批安装通过。两处 SQL 依赖改用支持 Java 8 的 JSqlParser 4.9，适配括号表达式和多语句检查，修复 Kotlin 虚拟线程测试的版本判断。默认构建在 JDK 8 实跑通过 13,597 项、跳过 88 项。OpenAI、Gemini、Anthropic 的测试夹具依赖 Java 17，另在 JDK 17 通过 1,323 项、跳过 30 项。JDK 8 另跑了模型提供方运行时和 Easy RAG 测试。另跑 Boot 2 Starter 23 项和独立消费测试 1 项，全部通过。
- 上游提交 `fe0df59554b1`，兼容分支提交 `0bdabde68cb2`。
- 同批模块版本为 `1.26.0-beta36-jdk8-preview-20261218`。

## 后续开发 · 2026-12-18

- JDK 8 本地模型补验（2026-12-18）已解压核对全部 10 个嵌入模型 JAR，ONNX 权重 SHA-256 与各模块 POM 一致，隔离 Maven 仓库中的安装包也逐一匹配。Easy RAG 本地测试通过。

- JDK 8 兼容线全量回归（2026-12-18）覆盖 119 个模块，分批安装通过。两处 SQL 依赖改用支持 Java 8 的 JSqlParser 4.9，适配括号表达式和多语句检查，修复 Kotlin 虚拟线程测试的版本判断。默认构建在 JDK 8 实跑通过 13,597 项、跳过 88 项。OpenAI、Gemini、Anthropic 的测试夹具依赖 Java 17，另在 JDK 17 通过 1,323 项、跳过 30 项。JDK 8 另跑了模型提供方运行时和 Easy RAG 测试。另跑 Boot 2 Starter 23 项和独立消费测试 1 项，全部通过。

- 同步上游 `fe0df5955`。1.26.0 / beta36 开发版已验证工具调用、MCP 传输和 Agentic 工作流。JDK 8 分支适配了工具取消、子进程退出和 Agentic 补偿逻辑。Infinispan 保留 Hot Rod 13 的缓存创建重试，关闭时只回收由存储自行创建的连接管理器。Docker Infinispan 16.3.1 的 25 项集成测试通过。

## 1.25.0-jdk8-preview-20261202
- 目标环境为 Spring Boot 2.7.18 和 JDK 8。
- 同步 Anthropic 模型列表和流式响应回归测试，并更新上游文档。
- 上游提交 `7139c3ac0063`，兼容分支提交 `4e5d2cd7d3a9`。
- 同批模块版本为 `1.25.0-beta35-jdk8-preview-20261202`。

## 1.25.0-jdk8-preview-20261128

- 目标环境为 Spring Boot 2.7.18 和 JDK 8。
- 更新 MCP transport customizer、Agentic 和 Infinispan 全文检索。JDK 8 继续使用 Hot Rod 13。
- 上游提交 `c6f04be2c24b`，兼容分支提交 `21ffacd937a9`。
- 同批模块版本为 `1.25.0-beta35-jdk8-preview-20261128`。
