# 芋道 LangChain4j 兼容版

本发布标签的 Maven BOM 为 `cn.iocoder.langchain4j:langchain4j-bom:1.26.0-preview-20261219`。

JDK 25 全量回归（2026-12-18）默认 127 个模块安装成功，15,735 项通过、118 项跳过。另验 10 个本地模型安装包的权重和 Boot 3.5.15、4.2.0 独立消费。Jackson 双向读写矩阵保留 Boot 4.1.2，增加 4.2.0，Boot 2 / JDK 8 与 Boot 3、4 / JDK 17、25 的 19 步全部通过。

JDK 17 全量回归（2026-12-18）覆盖默认 127 个模块，分批安装通过，15,734 项通过、119 项跳过。修正集成测试和文档助手的 Maven 坐标，使其引用本仓源码版本。A2A 模块复跑 132 项通过。另验 Boot 3.5.15、4.2.0 独立消费，并逐一校验 10 个本地模型安装包的权重。

开发版 starter 和独立验证工程已切换到 1.26.0 / beta36。Boot 2.7.18（JDK 8）、3.5.15 和 4.2.0（JDK 17、25）独立消费测试通过。Jackson 2 与 3 双向互读使用 Boot 2.7.18、3.5.15、4.1.2，覆盖工具参数、多模态消息与结构化输出。

## 现代分支的常规发布范围

[release-modules.txt](release-modules.txt) 是 `main` 的发布清单。构建发布 BOM 时按清单选取模块，同时核对父 POM 和运行时依赖，避免只发布核心库而遗漏扩展。JDK 8 分支使用独立清单。

自 `1.26.0-preview-20261219` 起，JDK 17 和 25 共用的 BOM 覆盖以下五个扩展。导入 `cn.iocoder.langchain4j:langchain4j-bom` 后，按需添加同组的依赖，省略模块版本。

| 用途 | artifactId |
| --- | --- |
| Anthropic | `langchain4j-anthropic` |
| Google Gemini | `langchain4j-google-ai-gemini` |
| Ollama | `langchain4j-ollama` |
| Qdrant | `langchain4j-qdrant` |
| Milvus | `langchain4j-milvus` |

三个模型模块使用与 BOM 相同的版本。两个向量库由 BOM 选择同日的 beta36 版本，无需 `-jdk8` 依赖。Spring Boot 3 和 4 仍须分别选择对应的 starter。

## Maven 最新发布（2026-12-18）

按宿主环境选择 `cn.iocoder.langchain4j:langchain4j-bom` 版本。

| 分支 | 目标环境 | 版本 | Maven 仓库 |
| --- | --- | --- | --- |
| `main` | Boot 3.5.15／4.2.0 共用，JDK 17、25 | `1.26.0-preview-20261218` | [Central](https://repo.maven.apache.org/maven2/cn/iocoder/langchain4j/langchain4j-bom/1.26.0-preview-20261218/langchain4j-bom-1.26.0-preview-20261218.pom) · [阿里云](https://maven.aliyun.com/repository/public/cn/iocoder/langchain4j/langchain4j-bom/1.26.0-preview-20261218/langchain4j-bom-1.26.0-preview-20261218.pom) |
| `main-jdk8` | Boot 2.7.18／JDK 8 | `1.26.0-jdk8-preview-20261218` | [Central](https://repo.maven.apache.org/maven2/cn/iocoder/langchain4j/langchain4j-bom/1.26.0-jdk8-preview-20261218/langchain4j-bom-1.26.0-jdk8-preview-20261218.pom) · [阿里云](https://maven.aliyun.com/repository/public/cn/iocoder/langchain4j/langchain4j-bom/1.26.0-jdk8-preview-20261218/langchain4j-bom-1.26.0-jdk8-preview-20261218.pom) |

Boot 3 使用 `langchain4j-spring-boot-starter`。Boot 4 使用 `langchain4j-spring-boot4-starter`。

本分支的发版提交和变更见 [Git tag](https://github.com/yudaocode/yudao-langchain4j/tree/v1.26.0-preview-20261218) 与 [CHANGELOG-YUDAO.md](CHANGELOG-YUDAO.md)。

现代源码的核心、BOM 和 starter 统一使用 `cn.iocoder.langchain4j`。将官方提供的模型 starter 与芋道核心搭配时，排除它传入的官方 LangChain4j 核心，保持类路径中只有一份。

现代路线已发布 [BOM `1.26.0-preview-20261218`](https://central.sonatype.com/artifact/cn.iocoder.langchain4j/langchain4j-bom/1.26.0-preview-20261218)，涵盖核心、Boot 3 和 4 starter、OpenAI、MCP、Skills 和 Infinispan 等共 14 个坐标。stable 与 beta 模块按 BOM 管理。发版记录见[芋道变更日志](CHANGELOG-YUDAO.md)。

1.26.0 / beta36 开发版已验证工具调用、MCP 传输和 Agentic 工作流。

上游源码已对齐至 `fe0df5955`。源码开发版为 1.26.0-SNAPSHOT、1.26.0-beta36-SNAPSHOT。上一轮现代 starter 已复验 Boot 3.5.15 与 4.2.0。 Infinispan 16.3.1 的向量查询与聊天记忆已使用 Hot Rod 原生异步接口，并通过 JDK 17、25 真库回归。

> 版本命名：保留当前源码基线的官方版本号；共用现代制品不加 JDK 后缀，隔离维护的兼容路线添加 `jdk8` / `jdk17` / `jdk25`。SNAPSHOT 尚未发布 Maven Central。JDK 路线后缀不等于最低字节码版本，框架依赖仍按 Boot 版本选择。
> 完整版本规则与预览命名见 [VERSIONING.md](VERSIONING.md)。


本仓库基于官方 LangChain4j 新版源码，为仍使用 **JDK 8 / Spring Boot 2.x** 的项目提供兼容分支，尽量保留新版本功能。上游作者、许可证和 Java 包名保留；以下说明之后继续保留官方 README。

| 分支 | 运行环境 | 使用方式 |
| --- | --- | --- |
| `main` | JDK 17+，Spring Boot 3.5 / 4.1 / 4.2 | [芋道现代启动器](spring-boot/README.md)提供对应 Boot 制品 |
| `main-jdk8` | JDK 8；Spring Boot 2.7.18 / Spring 5.3 | 使用 `cn.iocoder.langchain4j` 兼容制品 |

GitHub：[yudaocode/yudao-langchain4j](https://github.com/yudaocode/yudao-langchain4j) · Gitee：[yudaocode/yudao-langchain4j](https://gitee.com/yudaocode/yudao-langchain4j)

Boot 3.5.15、Boot 4.1.2 的芋道启动器支持用普通 `@Bean` 工厂方法注册工具，声明返回类型为含 `@Tool` 的具体类。核心支持在 classpath 上调用包级可见 `@AiService` 接口的默认方法。两条现代路线在 JDK 17、25 各通过独立安装包测试，Boot 2.7.18 / JDK 8 使用同一份测试源码也通过。覆盖工具调用、RAG、默认方法和 SSE。见[坐标与复验命令](spring-boot/README.md)。

## JDK 8 / Boot 2 如何使用

Boot 2 / JDK 8 已发布芋道兼容版。导入 [`cn.iocoder.langchain4j:langchain4j-bom:1.26.0-jdk8-preview-20261218`](https://central.sonatype.com/artifact/cn.iocoder.langchain4j/langchain4j-bom/1.26.0-jdk8-preview-20261218)，stable 模块使用 `1.26.0-jdk8-preview-20261218`，beta 模块使用 `1.26.0-beta36-jdk8-preview-20261218`。BOM 管理两类坐标，Java 包名沿用 `dev.langchain4j`。

首批发布 75 个坐标，覆盖核心、Boot 2 starter、已纳入发行的适配器和 Easy RAG 依赖的量化 BGE 模型。其余预训练模型、暂缓的云模块和 Hibernate 仍可按源码说明构建。已发布范围以公开 BOM 为准。

使用官方 `spring-boot-starter-parent:2.7.18` 时，还需设置以下三个属性：Boot 父 POM 直接管理这些依赖，Maven 中导入 BOM 不能覆盖父 POM 的直接声明。仅导入 Boot BOM 的项目应将兼容 BOM 放在 Boot BOM 前，并核对最终依赖树。

```xml
<properties>
    <httpclient5.version>5.6.5</httpclient5.version>
    <httpcore5.version>5.4.4</httpcore5.version>
    <logback.version>1.2.13</logback.version>
</properties>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>cn.iocoder.langchain4j</groupId>
            <artifactId>langchain4j-bom</artifactId>
            <version>1.26.0-jdk8-preview-20261218</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>cn.iocoder.langchain4j</groupId>
        <artifactId>langchain4j-spring-boot-starter</artifactId>
    </dependency>
    <dependency>
        <groupId>cn.iocoder.langchain4j</groupId>
        <artifactId>langchain4j-open-ai-spring-boot-starter</artifactId>
    </dependency>
</dependencies>
```

```yaml
langchain4j:
  open-ai:
    chat-model:
      base-url: https://api.openai.com/v1
      api-key: ${OPENAI_API_KEY}
      model-name: gpt-4o-mini
```

```java
@AiService
public interface Assistant {
    String chat(String message);
}
```

通过 Spring 注入 `Assistant` 后调用 `chat`。独立 Java 项目可以引入兼容版 `langchain4j` 和 `langchain4j-open-ai`，使用原有 builder API。不要在同一个运行时混用官方与兼容版同名核心模块；它们的 Java 包名相同。Java 8 的 `Flow` 等新 JDK API 使用窄桥接类型，不能将它视为与官方 JDK 17 制品完全二进制兼容。

## Jackson 2／3 JSON 互读

同一套工具参数、消息和结构化输出样例，覆盖 Boot 2.7.18／JDK 8 与 Boot 3.5.15、4.1.2 各在 JDK 17、25 上的双向读写。使用 Boot 3.5.15 BOM 与 Jackson 3.3.0 时，显式管理 `jackson-annotations:2.23`。见 [覆盖示例与复验命令](compatibility-tests/jackson-wire)。

## GraalVM 独立 worker

GraalVM Polyglot 模块提供独立 worker 入口，可与 Boot 2 / JDK 8 应用配套。实际执行使用 JDK 17 或 25，并复用模块的 JavaScript 和 Python 引擎。见 [worker 说明](code-execution-engines/langchain4j-code-execution-engine-graalvm-polyglot/README-PROCESS.md)。

支持范围、构建步骤与验证边界见 **`main-jdk8` 分支的 [COMPATIBILITY.md](https://github.com/yudaocode/yudao-langchain4j/blob/main-jdk8/COMPATIBILITY.md)**。BOM 仅列入已纳入兼容构建的模块；其余上游模块源码保留，不代表已经支持 Java 8。

## Hibernate Milvus（Boot 4）

Boot 4.1.2／JDK 17、25 已通过 Milvus 2.6.27 Standalone 的标量 HQL、带过滤的向量 HQL 和 `HibernateEmbeddingStore` 检索。Spring 的 JPA 事务边界可以提交 Hibernate 待写实体。flush 前回滚会丢弃待写实体，flush 后回滚仍可查到已写入 Milvus 的数据。当前 Hibernate NoSQL Milvus 驱动缺少数据库级回滚。[Docker 复验](compatibility-tests/hibernate-milvus-boot4)


## Hibernate pgvector（Boot 4）

Boot 4.1.2／JDK 17、25 已使用 Docker PostgreSQL 17 和 pgvector 0.8.6 验证标量 HQL、带过滤的余弦距离 HQL、`HibernateEmbeddingStore` 检索和 JPA 提交。显式 flush 后回滚，独立 PostgreSQL JDBC 连接确认对应记录为 0 行。[Docker 复验](compatibility-tests/hibernate-pgvector-boot4)


## Hibernate pgvector（Boot 3）

Boot 3.5.15／JDK 17、25 使用默认 Hibernate ORM 6.6.53.Final，在 Docker PostgreSQL 16、17 上验证了 pgvector HQL、提交、flush 后回滚、批量删除及 JSON 元数据过滤。通过 `EmbeddingStore<TextSegment>` 写入元数据、按条件检索和删除，过滤在向量结果截断前执行。Boot 3 parent 下显式添加与 `hibernate.version` 一致的 `hibernate-vector`。[依赖与复验步骤](compatibility-tests/hibernate-pgvector-boot3)


---

# LangChain4j

[![Build Status](https://img.shields.io/github/actions/workflow/status/langchain4j/langchain4j/main.yaml?branch=main&style=for-the-badge&label=CI%20BUILD&logo=github)](https://github.com/langchain4j/langchain4j/actions/workflows/main.yaml)
[![Maven Version](https://img.shields.io/maven-central/v/dev.langchain4j/langchain4j?logo=apachemaven&style=for-the-badge)](https://central.sonatype.com/artifact/dev.langchain4j/langchain4j)
[![License](https://img.shields.io/github/license/langchain4j/langchain4j?style=for-the-badge)](https://github.com/langchain4j/langchain4j/blob/main/LICENSE)

[![Discord](https://img.shields.io/discord/1156626270772269217?logo=discord&style=for-the-badge)](https://discord.gg/JzTFvyjG6R)
[![BlueSky](https://img.shields.io/badge/@langchain4j-follow-blue?logo=bluesky&style=for-the-badge)](https://bsky.app/profile/langchain4j.dev)
[![X](https://img.shields.io/badge/@langchain4j-follow-blue?logo=x&style=for-the-badge)](https://x.com/langchain4j)

LangChain4j is an open-source Java library for building applications and agents powered by large language models
(LLMs).

Quarkus, Helidon, Micronaut, Apache Camel, Camunda, Kestra and WildFly [build on LangChain4j](#built-on-langchain4j).
[![GitHub stars](https://img.shields.io/github/stars/langchain4j/langchain4j?style=flat&label=GitHub%20stars)](https://github.com/langchain4j/langchain4j/stargazers)
[![Contributors](https://img.shields.io/github/contributors/langchain4j/langchain4j?style=flat&label=contributors)](https://github.com/langchain4j/langchain4j/graphs/contributors)
· [A new release about every three weeks](https://github.com/langchain4j/langchain4j/releases).

- **One API for many providers:** 20+ LLM providers and 40+ embedding (vector) stores. Switch between them without
  rewriting your code.
- **Building blocks that feel like plain Java:** AI Services, tools, MCP, RAG, agents, guardrails, structured outputs,
  chat memory, observability and testing support.
- **Works where your code runs:** plain Java, Quarkus, Spring Boot, Helidon, Micronaut and Jakarta EE.

## Quick start

Add the dependencies (Java 17 or newer):

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j</artifactId>
    <version>1.25.0</version>
</dependency>
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-open-ai</artifactId>
    <version>1.25.0</version>
</dependency>
```

Describe what you need as a Java interface, give the model a tool, and let LangChain4j do the rest:

```java
interface Assistant {

    @SystemMessage("You are a friendly support agent of an online shop.")
    String chat(String userMessage);
}

class OrderTools {

    @Tool("Returns the delivery status of an order")
    String getOrderStatus(String orderId) {
        return "Order " + orderId + ": shipped, arrives tomorrow";
    }
}

ChatModel model = OpenAiChatModel.builder()
        .apiKey(System.getenv("OPENAI_API_KEY"))
        .modelName("gpt-6-luna")
        .reasoningEffort("none") // tools with this model need it, see Get Started
        .build();

Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(model)
        .tools(new OrderTools())
        .build();

String answer = assistant.chat("Where is my order 12345?");
// Your order 12345 has shipped and is expected to arrive tomorrow.
```

LangChain4j implements the `Assistant` interface for you. It sends the message to the model, runs `getOrderStatus`
when the model asks for it, and returns the model's final answer. To use another provider, such as a local model with
Ollama, you add its dependency and change how `model` is created. The model and its integration need to support the
features you use, such as tool calling: see the [comparison table](https://docs.langchain4j.dev/integrations/language-models/).

Continue with the [Get Started guide](https://docs.langchain4j.dev/get-started), which also shows the complete
program, and the [AI Services tutorial](https://docs.langchain4j.dev/tutorials/ai-services).
Using Quarkus, Spring Boot, Helidon or Micronaut? See [Frameworks](#frameworks).

## Features

- [AI Services](https://docs.langchain4j.dev/tutorials/ai-services): declare a Java interface and LangChain4j
  implements it. Methods can return text, your own classes and records, or a stream of tokens.
- [Tools](https://docs.langchain4j.dev/tutorials/tools) and [MCP](https://docs.langchain4j.dev/tutorials/mcp): let
  the model call your Java methods and the tools of Model Context Protocol servers.
- [RAG (retrieval-augmented generation)](https://docs.langchain4j.dev/tutorials/rag): load, split, embed and
  retrieve your documents, from a few lines of "Easy RAG" to a fully customized pipeline.
- [Agents](https://docs.langchain4j.dev/tutorials/ai-agents-in-java): workflows (sequence, loop, parallel,
  conditional), supervisor agents, more agentic patterns, human-in-the-loop steps, A2A, and runs that can be
  suspended, persisted and resumed ([full guide](https://docs.langchain4j.dev/tutorials/agents)).
- [Structured outputs](https://docs.langchain4j.dev/tutorials/structured-outputs): get answers as Java objects.
- [Chat memory](https://docs.langchain4j.dev/tutorials/chat-memory): keep the conversation, in memory or in a store.
- [Guardrails](https://docs.langchain4j.dev/tutorials/guardrails): check inputs and outputs, and let the model retry;
  [tool guardrails](https://docs.langchain4j.dev/tutorials/tool-guardrails) check the calls and the results of tools.
- [Streaming](https://docs.langchain4j.dev/tutorials/response-streaming) and
  [non-blocking calls](https://docs.langchain4j.dev/tutorials/non-blocking).
- Multimodal inputs: text, images, audio, video and PDF, depending on the model and the integration (see the
  [comparison table](https://docs.langchain4j.dev/integrations/language-models/)).
- [Observability](https://docs.langchain4j.dev/tutorials/observability): listeners for model calls, tools, RAG and
  AI Service events, and Micrometer metrics.
- [Testing](https://docs.langchain4j.dev/tutorials/testing): mock models for fast unit tests, and checks that use a
  model as a judge.
- [Decision services](https://docs.langchain4j.dev/tutorials/decision-services): ask typed questions (yes/no, one of
  several options) through plain Java interfaces.

Not sure where to start? [When to use what](https://docs.langchain4j.dev/when-to-use-what) compares AI Services,
agents, the low-level API and the framework integrations.

## Integrations

- **LLM providers:** OpenAI, Anthropic, Google Gemini, Amazon Bedrock, Azure OpenAI, Mistral AI, Ollama and
  [many more](https://docs.langchain4j.dev/integrations/language-models/).
- **Embedding (vector) stores:** PostgreSQL (pgvector), Elasticsearch, OpenSearch, MongoDB Atlas, Redis, Milvus,
  Qdrant, Pinecone, Weaviate, Chroma and
  [many more](https://docs.langchain4j.dev/integrations/embedding-stores/).
- **Also:** [embedding models](https://docs.langchain4j.dev/category/embedding-models) (including models that run
  inside your JVM), [document loaders](https://docs.langchain4j.dev/category/document-loaders) and
  [parsers](https://docs.langchain4j.dev/category/document-parsers),
  [re-ranking models](https://docs.langchain4j.dev/category/scoring-reranking-models),
  [image models](https://docs.langchain4j.dev/category/image-models),
  [web search engines](https://docs.langchain4j.dev/category/web-search-engines) and more.

Many integrations are maintained by the community in the
[langchain4j-community](https://github.com/langchain4j/langchain4j-community) repository.

## Frameworks

- **Quarkus:** the [Quarkus LangChain4j extension](https://docs.quarkiverse.io/quarkus-langchain4j/dev/index.html)
  ([samples](https://github.com/quarkiverse/quarkus-langchain4j/tree/main/samples)).
- **Spring Boot:** [Spring Boot starters](https://docs.langchain4j.dev/tutorials/spring-boot-integration) for Spring
  Boot 3.5+ and 4.
- **Helidon:** [Helidon integration](https://docs.langchain4j.dev/tutorials/helidon-integration).
- **Micronaut:** [Micronaut LangChain4j](https://micronaut-projects.github.io/micronaut-langchain4j/latest/guide/).
- **Jakarta EE:** [LangChain4j CDI](https://github.com/langchain4j/langchain4j-cdi).
- **Kotlin:** [coroutine support](https://docs.langchain4j.dev/tutorials/kotlin).

## Built on LangChain4j

Projects maintained by a foundation or a well-known company that use LangChain4j in a released version:

- [Quarkus](https://docs.quarkiverse.io/quarkus-langchain4j/dev/index.html),
  [Helidon](https://github.com/helidon-io/helidon-extensions/blob/main/extensions/langchain4j/docs/README.md) and
  [Micronaut](https://micronaut-projects.github.io/micronaut-langchain4j/latest/guide/): their own LangChain4j
  integrations (see [Frameworks](#frameworks)).
- [Apache Camel](https://camel.apache.org/components/latest/langchain4j-chat-component.html): LangChain4j components
  for integration routes.
- [Camunda](https://docs.camunda.io/docs/components/connectors/out-of-the-box-connectors/agentic-ai-aiagent/): the
  AI Agent connector for process orchestration.
- [Kestra](https://github.com/kestra-io/plugin-ai): the AI plugin for workflow orchestration.
- [WildFly](https://github.com/wildfly-extras/wildfly-ai-feature-pack): the AI feature pack.

## Versions and compatibility

- LangChain4j needs Java 17 or newer.
- [Release notes](https://github.com/langchain4j/langchain4j/releases) for every version.
- Use the `langchain4j-bom` to keep the versions of the LangChain4j modules in line, including the Spring Boot
  starters. Community integrations have their own `langchain4j-community-bom`. The
  [Get Started guide](https://docs.langchain4j.dev/get-started) shows how. With Quarkus, use the LangChain4j version
  that the Quarkus platform brings.
- Modules with a `-beta` version (for example `1.25.0-beta35`) and APIs marked `@Experimental` can still change in a
  future release.
- [Stability and versioning](https://docs.langchain4j.dev/stability-and-versioning) explains what stable, `-beta` and
  `@Experimental` mean, how breaking changes and deprecations are handled, and which older versions get fixes.

## Learn

- [Documentation](https://docs.langchain4j.dev) and [Javadoc](https://docs.langchain4j.dev/apidocs/index.html)
- [Ask the documentation chatbot](https://chat.langchain4j.dev/) (experimental)
- [Examples](https://github.com/langchain4j/langchain4j-examples): plain Java, Quarkus, Spring Boot, Helidon and more,
  and the [Quarkus LangChain4j samples](https://github.com/quarkiverse/quarkus-langchain4j/tree/main/samples)
- [LangChain4j for Beginners](https://github.com/microsoft/LangChain4j-for-Beginners), a free course by Microsoft
- [Useful materials](https://docs.langchain4j.dev/useful-materials)
- Using a coding agent? Point it to [llms.txt](https://docs.langchain4j.dev/llms.txt), or add `.md` to the address
  of any documentation page.

## Not a port of LangChain

Despite the name, LangChain4j is not a Java port of LangChain (Python). It is designed from the ground up for Java:
type safety, POJOs, annotations, interfaces, dependency injection and fluent APIs. Its API, internals and release
cycle are independent of the Python project.

## Get help

Ask on [Discord](https://discord.gg/JzTFvyjG6R) or in
[GitHub Discussions](https://github.com/langchain4j/langchain4j/discussions).
To request a feature or report a bug, [open an issue](https://github.com/langchain4j/langchain4j/issues/new/choose).
To report a security vulnerability, follow [SECURITY.md](https://github.com/langchain4j/langchain4j/blob/main/SECURITY.md)
and do not open a public issue.

## Contribute

See the [contribution guidelines](https://github.com/langchain4j/langchain4j/blob/main/CONTRIBUTING.md).

## License

LangChain4j is released under the [Apache License 2.0](https://github.com/langchain4j/langchain4j/blob/main/LICENSE).
