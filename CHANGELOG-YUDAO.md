# 芋道兼容版变更记录

## 1.26.0-preview-20261219

- 目标环境为 Spring Boot 3／4 和 JDK 17、25。
- 现代版保留原有 14 个坐标，新增 Anthropic、Google AI Gemini、Ollama、Qdrant、Milvus，纳入常规发布清单与 BOM。
- 上游提交 `fe0df59554b1`，兼容分支提交 `30442ac78657`。
- 同批模块版本为 `1.26.0-beta36-preview-20261219`。
- JDK 17、25 各运行 1,109 项扩展测试，1,101 项通过、8 项 TCK 跳过，无失败。
- Central 与阿里云 public 的 19 个 POM、16 个主 JAR 均与签名清单匹配。两仓均使用独立缓存验证 JDK 17、25 消费，三个模型通过本地 HTTP 模拟请求，两个向量库验证构建器和客户端类加载。

## 1.26.0-preview-20261218

- 目标环境为 Spring Boot 3／4 和 JDK 17、25。
- 上游提交 `fe0df59554b1`，兼容分支提交 `204496330aeb`。
- 同批模块版本为 `1.26.0-beta36-preview-20261218`。
- Maven 制品已从 Central 和阿里云逐一回读，主 JAR 与 POM 的 SHA-256 校验一致。
- JDK 25 全量回归（2026-12-18）默认 127 个模块安装成功，15,735 项通过、118 项跳过。另验 10 个本地模型安装包的权重和 Boot 3.5.15、4.2.0 独立消费。Jackson 双向读写矩阵保留 Boot 4.1.2，增加 4.2.0，Boot 2 / JDK 8 与 Boot 3、4 / JDK 17、25 的 19 步全部通过。

- JDK 17 全量回归（2026-12-18）覆盖默认 127 个模块，分批安装通过，15,734 项通过、119 项跳过。修正集成测试和文档助手的 Maven 坐标，使其引用本仓源码版本。A2A 模块复跑 132 项通过。另验 Boot 3.5.15、4.2.0 独立消费，并逐一校验 10 个本地模型安装包的权重。

- 开发版 starter 和独立验证工程已切换到 1.26.0 / beta36。Boot 2.7.18（JDK 8）、3.5.15 和 4.2.0（JDK 17、25）独立消费测试通过。Jackson 2 与 3 双向互读使用 Boot 2.7.18、3.5.15、4.1.2，覆盖工具参数、多模态消息与结构化输出。

- 同步上游 `fe0df5955`。1.26.0 / beta36 开发版已验证工具调用、MCP 传输和 Agentic 工作流。

## 1.25.0-preview-20261202
- 目标环境为 Spring Boot 3／4 和 JDK 17、25。
- 同步 Anthropic 模型列表和流式响应回归测试，并更新上游文档。
- 上游提交 `7139c3ac0063`，兼容分支提交 `a9c799902fc0`。
- 同批模块版本为 `1.25.0-beta35-preview-20261202`。

## 1.25.0-preview-20261128

- 目标环境为 Spring Boot 3／4 和 JDK 17、25。
- 更新 MCP transport customizer、Agentic 和 Infinispan 全文检索。JDK 8 继续使用 Hot Rod 13。
- 上游提交 `c6f04be2c24b`，兼容分支提交 `98b52c681826`。
- 同批模块版本为 `1.25.0-beta35-preview-20261128`。

## 1.25.0-preview-20261120 · 2026-11-20

[Git tag](https://github.com/yudaocode/yudao-langchain4j/tree/v1.25.0-preview-20261120) · [Maven Central BOM](https://central.sonatype.com/artifact/cn.iocoder.langchain4j/langchain4j-bom/1.25.0-preview-20261120)

- 将现代模块与 BOM 的 Maven 坐标统一为 `cn.iocoder.langchain4j`，沿用 `dev.langchain4j` Java 包名。
- 纳入此前的异步异常回传与 Infinispan 16.3.1 异步向量和记忆适配。
- Boot 3.5.15 与 4.2.0 各在 JDK 17、25 验证安装后的 starter、工具调用和 SSE。

适用于 Boot 3.5.15／4.2.0 和 JDK 17／25。beta 模块使用 1.25.0-beta35-preview-20261120。

上游提交 `c5f5d093f`，兼容分支源码 `9f1f26a47`。
