### 产品简介

**Quiver** 是一款纯 .NET 实现的嵌入式向量数据库，无任何原生依赖，以进程内库的形式运行，无需独立部署数据库服务器。它借鉴 EF Core 的 `DbContext` 设计模式，让开发者通过 `[QuiverKey]`、`[QuiverVector]`、`[QuiverIndex]` 等声明式特性定义实体与索引策略，框架在运行时自动完成模型发现、索引构建和持久化管理。

**核心能力一览**：

- **Code-First 声明式建模** —— 像 EF Core 一样用特性标记实体类，框架自动反射发现并注册 `QuiverSet<T>` 集合，零配置即可使用。
- **多种 ANN 索引算法** —— 内置 Flat（暴力搜索）、HNSW（分层可导航小世界图）、IVF（倒排文件索引）、KDTree（KD 树）四种索引，覆盖从小数据量精确搜索到百万级近似搜索的全场景需求。
- **二进制主存储 + 增量追加** —— v4 采用段式二进制格式（`QDB\x04`）作为唯一主存储路径。`SaveAsync()` 原子全量快照，`AppendAsync()` / `FlushTombstonesAsync()` 只追加新段 + 重写 footer，磁盘开销 O(Δ)，不会出现 WAL 那种内存翻倍。`QuiverDbFile.MergeAsync` / `InspectAsync` 提供文件级合并与诊断。JSON / XML 仅作为 `ExportAsync` / `ImportAsync` 旁路。
- **开箱即用的并发安全** —— `QuiverSet<T>` 内部通过 `ReaderWriterLockSlim` 实现读写分离锁，多线程并发搜索与写入天然安全，无需外部加锁。
- **9 种距离度量 + 自定义相似度** —— 内置 Cosine、Euclidean、DotProduct、Manhattan、Chebyshev、Pearson、Hamming、Jaccard、Canberra。还支持用户通过 `CustomSimilarity` 属性接入自定义 `ISimilarity<float>` 实现。
- **SIMD 硬件加速** —— 全部相似度实现均基于内部 `VectorMath` helper 与 `Vector<float>` SIMD 指令，自动适配 SSE4 / AVX2 / AVX-512 寄存器宽度，无需 `System.Numerics.Tensors`。
- **Schema Migration** —— 支持加载时通过 `ConfigureMigration<T>()` 声明属性重命名和值转换规则。新增/删除字段无需配置——新字段取默认值，删除字段静默跳过。

**典型应用场景**：语义搜索、RAG（检索增强生成）、人脸识别、以图搜图、推荐系统、多模态检索等。

> ⚠️ **Native AOT 兼容性**：Quiver **不兼容 Native AOT 发布**。框架在启动时通过运行时反射扫描 `QuiverSet<T>` 属性及 `[QuiverKey]` / `[QuiverVector]` / `[QuiverIndex]` / `[QuiverLargeField]` 特性，并编译表达式树访问器（`Expression.Lambda(...).Compile()`）——这两项机制均不被 Native AOT 支持。Quiver 仅面向标准 JIT / .NET 10 运行时。

---

### 创作梗概

Quiver 的创作灵感，最早可追溯到我编写 `Vorcyc.AwesomeAI.Ash` 类，该类用以提供简单的向量存储和检索功能，满足一些轻量级的语义搜索需求。虽然 Ash 在设计上追求极简和易用，但随着应用场景的升级，设计瓶颈也愈发明显：

- **表结构不可自定义** —— `Ash` 的存储架构由框架内部固定，使用者只能按照预设的字段布局存取数据，无法根据业务需求自由定义实体的属性和结构。当需要为不同场景（如人脸识别、文档检索、多模态搜索）设计差异化的数据模型时，这一限制显得尤为突出。
- **仅支持暴力搜索** —— `Ash` 的检索方式为逐条遍历、逐一计算相似度的暴力搜索（Brute-Force），时间复杂度为 O(n×d)。在数据量较小时尚可接受，但当向量规模增长到数万乃至数十万条时，搜索延迟急剧上升，缺乏近似最近邻（ANN）索引的支持使其难以胜任对响应速度有要求的生产场景。
- **不支持并发操作** —— `Ash` 的内部数据结构未做任何线程同步保护，在多线程环境下同时执行读写操作会导致数据竞争和不可预期的异常。对于需要并发查询的服务端场景（如 ASP.NET Web API 同时处理多个搜索请求），使用者必须在外部自行加锁，既增加了使用复杂度，又容易因锁粒度不当引发性能瓶颈或死锁风险。

在反思这些痛点的过程中，EF Core 的设计哲学带来了关键启发——尤其是其"通过代码定义架构（Code-First）"的理念：开发者只需用特性（Attribute）标记实体类的属性，框架便自动完成模型发现、关系映射和数据持久化，整个过程声明式且无侵入。同时，Python 中的 Annoy（全称 Approximate Nearest Neighbors Oh Yeah）轮子也给了我启发，但它的 .NET 包装 HNSWSharp 不支持类似于结构化数据库的设计，且仅提供 HNSW 一种索引类型，缺乏灵活性和多样性。

于是，我决定设计一个全新的向量数据库框架，既要保持 EF Core 式的易用性和声明式建模，又要支持多种 ANN 索引算法以适应不同规模和性能需求的场景，同时还要内置并发安全机制和高效的持久化方案。

---

