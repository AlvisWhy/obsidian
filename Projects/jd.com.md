**Browser-based Product Data Ingestion and RAG Knowledge Integration System**

也就是一个由业务人员触发、浏览器插件执行采集、直接接入内部存储和检索系统的数据接入工具。

从 Data Engineer / Data Platform Engineer 的角度，我建议重点讲三个技术问题：

1. 如何从不同页面抽取异构数据，并统一数据结构？
    
2. 如何把 JSON、图片等混合数据直接接入 Bucket 和 Elasticsearch？
    
3. 如何让 Elasticsearch 中的数据支持后续 Embedding 和 RAG Retrieval？

下面我会按照你确认的实现情况来设计，不会把未知的部分直接当成已实现功能。

# **一、根据现有信息还原项目架构**

## **1. 已知的项目事实**

|技术环节|已确认信息|
|---|---|
|数据来源|京东内部商品平台|
|采集方式|Browser Extension|
|插件框架|Plasmo、React|
|自动化工具|Puppeteer|
|数据类型|文本、表格、图片等混合数据|
|数据处理|OpenAI API 参与内容提取或总结|
|数据格式|JSON + 图片等文件|
|上传方式|插件直接触发内部上传接口|
|数据存储|Internal Bucket + Elasticsearch|
|Embedding|你记得与 Elasticsearch 侧有关|
|下游应用|AI Shopping Assistant / RAG|

目前还不确定的是：

- Bucket 和 ES 是否保存完全相同的数据。
    
- 图片是单独存 Bucket，还是也有其他存储方式。
    
- 插件是否通过一个统一 API 上传，还是分别调用两个 API。
    
- Embedding 是由 Elasticsearch Inference Pipeline 生成，还是外部模型服务生成后写入 ES。
    

最后一点尤其重要，后面会专门解释。

## **2. 推荐采用的项目架构**

## **JD.com — Product Knowledge Ingestion**

**Source Layer**

Internal Product Platform

Specifications

Reviews

Q&A

Images

**Extraction Layer**

**Plasmo + React + Puppeteer**

DOM Extraction / Dynamic Content / User-triggered Collection

**Data Structuring Layer**

**JavaScript + OpenAI APIs**

Content Extraction / JSON Structuring / Summarization

**Direct Upload**

Internal API / Upload Interface

User-triggered ingestion

**Object Storage**

JSON / Images / Files

**Elasticsearch**

Product Documents / Search / Vector Retrieval

**RAG Application**

Embedding → Retrieval → Context Assembly → LLM

根据已知事实构建的项目架构。Bucket 与 Elasticsearch 的具体数据分工、上传调用顺序仍待确认。

我建议你把这个架构分成两个逻辑部分讲。

**第一部分：Data Ingestion**

浏览器插件负责从业务页面收集数据，整理为 JSON 和文件，然后接入内部存储。

**第二部分：Knowledge Retrieval**

Elasticsearch 侧提供检索能力，Embedding 和向量搜索为 RAG 提供语义检索基础。

这样你就可以自然地把自己的工作与数据工程联系起来。

# **二、最值得深入的技术设计**

## **1. 为什么采用 JSON + 图片的混合数据结构？**

这是一个很好的 Data Modeling 面试话题。

因为不同类型的商品信息具有不同的数据结构。

例如：

- Product Specifications：Key-value / Table。
    
- Customer Reviews：Text。
    
- Product Q&A：Question-answer pairs。
    
- Product Images：Binary files / Image URLs。
    
- Product Videos：Media URLs / Metadata。
    

如果直接把所有信息拼成一个字符串，后续检索和数据管理都会比较困难。

因此，合理的设计是把商品数据分成两类。

### **A. Structured Metadata**

例如：

```
{
  "product_id": "100012345",
  "product_name": "Washing Machine A",
  "data_type": "product_specification",
  "brand": "Example Brand",
  "specifications": {
    "capacity": "10kg",
    "energy_rating": "A"
  },
  "source_url": "...",
  "collected_at": "2024-07-15T10:30:00Z"
}
```

### **B. Unstructured Content**

例如评价：

```
{
  "product_id": "100012345",
  "data_type": "review",
  "content": "The washing machine operates quietly...",
  "metadata": {
    "rating": 5
  },
  "source_url": "...",
  "collected_at": "2024-07-15T10:30:00Z"
}
```

图片则不适合直接转换成普通 JSON 文本存储。

可以使用类似下面的引用方式：

```
{
  "product_id": "100012345",
  "data_type": "product_image",
  "image_uri": "bucket/path/image_001.jpg",
  "image_type": "product_gallery"
}
```

这里的核心设计思想是：

**Separate binary content from searchable metadata.**

图片文件可以存放在 Object Storage，JSON 中保存图片的 URI 和关联商品信息。

但需要强调，这是推荐的数据模型。如果当时图片确实直接上传 Bucket、JSON 直接进入 ES，这个设计就可以用来解释两者的合理分工；如果实际并非如此，就不要把它说成已经实现的细节。

## **2. 插件直接上传，为什么仍然需要考虑数据可靠性？**

你确认是 direct upload，这意味着不是先经过 Kafka、Airflow 或 Spark 才写入存储。

它更接近一个同步或用户触发的 ingestion workflow。

例如：

```
User clicks Collect
        |
        v
Extract Product Data
        |
        v
Transform to JSON
        |
        v
Upload Files / Records
        |
        v
Receive Upload Response
```

这里有三个重要问题。

**问题一：网络请求失败怎么办？**

可以设计：

- HTTP status validation。
    
- Request timeout。
    
- Retry for transient errors。
    
- User-visible upload status。
    

**问题二：用户重复点击怎么办？**

可以根据商品 ID 和采集记录 ID 生成确定性 document ID，避免重复创建 Elasticsearch 文档。

**问题三：上传部分成功怎么办？**

假设 JSON 上传成功，但是图片上传失败。

这时不能简单地把整个流程标记为成功。

可以维护：

```
{
  "product_id": "100012345",
  "upload_status": {
    "metadata": "success",
    "images": "failed",
    "indexing": "pending"
  }
}
```

这属于一个很重要的 Data Platform 设计思想：

**Partial Failure Handling**

在分布式数据系统中，不同存储之间通常无法依靠一个普通 HTTP 请求实现真正的原子事务。

因此，通常采用状态记录、重试和补偿机制。

注意，这部分是可以用于面试解释的设计方案，不应声称原项目已经实现了这些状态管理功能。

## **3. Elasticsearch 侧的 Embedding：这里必须搞清楚**

你说 Embedding 生成位置是 Elasticsearch，这里有一个技术细节值得特别注意。

**Elasticsearch 本身既可以存储向量，也可以通过配置模型推理能力参与 Embedding 生成，但存储向量和生成向量是两个不同的过程。**

可以有两种架构。

### **方案 A：Elasticsearch Inference Pipeline**

Elasticsearch 支持通过 Inference API 和 Ingest Pipeline 集成模型推理。

**Document Ingestion**

JSON Product Document

Elasticsearch Ingest Pipeline

Inference Processor → Embedding Model

Store Dense Vector in Index

这种架构下，ES 接收文档后，可以通过配置的 inference processor 调用模型生成向量，再把向量写入索引。

### **方案 B：外部 Embedding 服务 + Elasticsearch**

**Document Ingestion**

Product JSON

Embedding API / Model Service

Vector + Metadata

Elasticsearch Vector Index

这里 ES 负责存储和检索向量，Embedding 是由外部模型服务生成的。

### **面试时应该怎么讲？**

在没有确认具体实现之前，最稳妥的表达是：

> Elasticsearch was used as part of the downstream search and vector retrieval layer. The collected product documents were integrated into the retrieval workflow, where embeddings were used to support semantic search.

如果面试官追问：

**Did Elasticsearch itself generate the embeddings?**

你需要先确认原系统是否使用了 ES Inference API 或 Ingest Pipeline。

不能仅仅因为 ES 中存在向量字段，就说 ES 负责了 Embedding Generation。

另外，RAG 的查询侧也需要对用户 Query 生成 embedding，不能只生成商品文档的向量。

## **4. 如何理解商品数据进入 RAG 之前的处理？**

你原来有 OpenAI API，这里可以把它解释为数据预处理的一部分，但要区分哪些是确定发生的，哪些是可选设计。

一个合理的处理流程是：

```
Raw Product Content
        |
        v
Content Extraction
        |
        v
Normalization
        |
        v
AI-based Summarization
        |
        v
Searchable Document
        |
        v
Embedding
        |
        v
Vector Index
```

这里值得掌握三个概念：

|技术|解决的问题|
|---|---|
|Normalization|统一不同来源的数据格式|
|Summarization|减少冗余内容，提取重要信息|
|Embedding|把文本转成适合语义检索的向量|

举个例子：

原始评价：

- 机器运行声音比较小。
    
- 脱水的时候有一些噪音。
    
- 洗净效果不错。
    
- 外观比较漂亮。
    

经过内容整理后，可以得到：

```
Performance:
- Good washing performance.
- Relatively quiet during normal operation.
- Some noise during spin cycles.

Appearance:
- Modern design.
```

但对于 RAG，建议保留原始评价和整理后的摘要，并通过 product_id 关联。

原因是 LLM 摘要可能丢失上下文或产生信息偏差，不能把生成内容当成未经验证的原始事实。

# **三、面试官最可能追问的 12 个问题**

下面我按照你的真实技术栈，补充一些更接近面试现场的问题。

## **A. Browser Extension & Data Extraction**

### **Q1. How did you handle different webpage structures?**

**Answer:**

We separated the extraction logic by content type instead of relying on a single generic parser.

For example, product specifications, customer reviews and Q&A sections had different DOM structures. We implemented dedicated extraction logic for each section and mapped the extracted fields into a common JSON structure.

This made the collection process easier to maintain when individual webpage sections changed.

### **Q2. How did you handle dynamically loaded content?**

**Answer:**

Some product information was rendered asynchronously or loaded only when users interacted with the page.

We used browser automation techniques to wait for relevant elements to appear and trigger interactions such as scrolling when necessary.

We also needed to distinguish between an empty section and a section that had not finished loading.

面试官可能追问：

- `waitForSelector()` 是什么？
    
- 固定 sleep 和等待 DOM 条件有什么区别？
    
- Lazy Loading 如何判断是否完成？
    

核心答案：优先使用条件等待，而不是依赖固定时间 sleep。

### **Q3. How did you handle images?**

**Answer:**

Images required different handling compared with textual content.

We extracted image URLs and associated metadata, such as product IDs and image categories. Image files could then be uploaded as binary objects, while their references and metadata could be maintained separately.

如果你们实际上使用的是图片 URL 而不是下载二进制文件，就应该据实说明。

## **B. Data Engineering**

### **Q4. How did you ensure data consistency across different content types?**

**Answer:**

We used a common product identifier to associate different types of collected information with the same product.

We also used a content-type field to distinguish specifications, reviews, Q&A and other information.

This allowed downstream systems to process and retrieve heterogeneous product data through a consistent document structure.

### **Q5. How would you prevent duplicate ingestion?**

**Answer:**

I would generate deterministic document IDs using a combination of product ID, content type and source record ID.

This allows repeated ingestion of the same record to update an existing document rather than creating another copy.

If the source does not provide a stable record ID, a normalized content hash can be used as an alternative, although it has limitations when content changes.

### **Q6. How would you handle schema changes?**

**Answer:**

I would separate common metadata from content-specific fields.

For example, product ID, content type and collection timestamp would remain common fields, while specifications and review attributes would be stored separately.

For Elasticsearch, I would carefully manage index mappings and avoid allowing uncontrolled dynamic fields to create mapping explosion.

这个答案很适合 Data Platform Engineer 面试，因为它体现了你对 Schema Evolution 的理解。

## **C. Storage & Elasticsearch**

### **Q7. Why use both object storage and Elasticsearch?**

**Answer:**

Object storage and Elasticsearch serve different purposes.

Object storage is suitable for retaining files and collected data, whereas Elasticsearch provides indexed search capabilities.

For example, image files and JSON payloads can be retained in object storage, while searchable metadata and text content can be indexed in Elasticsearch.

The exact separation depends on the ingestion design, but they should not be treated as interchangeable storage systems.

### **Q8. How does Elasticsearch support vector search?**

**Answer:**

Elasticsearch supports vector fields such as `dense_vector`.

Text is converted into numerical vectors by an embedding model. These vectors are indexed and later compared with query vectors using similarity metrics such as cosine similarity.

This allows semantic retrieval rather than relying exclusively on exact keyword matches.

### **Q9. What happens if an upload succeeds in one destination but fails in another?**

**Answer:**

This is a partial failure scenario.

I would track the ingestion status of each destination separately, retry transient failures and use deterministic document IDs to make indexing idempotent.

For larger-scale ingestion, I would decouple collection and indexing using a message queue or an asynchronous worker.

## **D. RAG & AI Data Processing**

### **Q10. Why did you use OpenAI APIs instead of directly indexing raw product reviews?**

**Answer:**

Raw product reviews often contain redundant expressions, informal language and irrelevant information.

AI-based processing can help extract key product attributes and summarize customer feedback, making the information easier to consume in downstream RAG applications.

However, I would retain the original review content to preserve source traceability and avoid losing information during summarization.

### **Q11. How do you choose the text that should be embedded?**

**Answer:**

I would prioritize semantically meaningful product content, including specifications, product descriptions and customer feedback.

I would avoid embedding unnecessary metadata such as collection timestamps or internal processing fields.

For long content, I would consider chunking it into smaller semantic units while retaining product ID and source metadata.

注意：如果你们实际没有做 Chunking，就不要说已经实现。可以把它作为后续优化方向。

### **Q12. How would you evaluate retrieval quality?**

**Answer:**

I would build a representative evaluation dataset containing product-related questions and their expected relevant documents.

Then I would evaluate retrieval metrics such as:

- Precision@K
    
- Recall@K
    
- Mean Reciprocal Rank (MRR)
    
- NDCG@K
    

For example, Recall@5 measures whether the expected relevant document appears within the top five retrieved results.

This helps determine whether problems originate from data coverage, embedding quality or retrieval configuration.

# **四、简历最终版本：我建议这样写**

你现在确认了直接上传、混合数据格式、Bucket 和 ES，以及 RAG 检索的参与经历，我建议使用以下版本。

**JD.com — Home Appliance Department** | Jun 2024 – Aug 2024  
**Software Developer Intern (RAG)**

- Developed a browser-based data collection tool using **Plasmo, Puppeteer and React**, enabling merchandising teams to extract heterogeneous product information, including specifications, customer reviews, Q&A content and images, from internal platforms.
    
- Implemented data extraction and structuring workflows using **JavaScript and OpenAI APIs**, organizing collected product information into structured JSON records and integrating mixed-format data into internal object storage and Elasticsearch for downstream retrieval.
    
- Integrated **embedding-based search and RAG retrieval workflows**, combining retrieved product information with knowledge-base context to support AI-powered product discovery and conversational shopping experiences.
    

这版没有刻意把你包装成一个完整的后端数据平台开发者，但已经把经历的重心从 Frontend Development 转移到了 Data Ingestion 和 Search Infrastructure。

# **五、你需要特别准备的三个系统设计问题**

这三个问题最能把项目从普通的 AI 应用开发提升到 Data Platform 的讨论层次。

|问题|面试官实际考察|
|---|---|
|How would you make the ingestion pipeline reliable?|Retry、Idempotency、Partial Failure|
|How would you scale it to millions of products?|Batch Processing、Async Architecture、Storage|
|How would you ensure data quality?|Schema Validation、Data Completeness、Consistency|

建议你把未来的演进架构理解成：

```
Browser Extension
       |
       v
Data Ingestion API
       |
       v
Object Storage (Raw)
       |
       v
Message Queue
       |
       v
Processing Workers
       |
       +------> Data Validation
       |
       +------> OpenAI Processing
       |
       v
Elasticsearch / Vector Index
       |
       v
RAG Application
```

这可以作为你回答系统设计题的架构，而不是原项目的实际架构。

还有一个安全方面的细节：浏览器插件直接上传数据，并不意味着应该把 Bucket 或 Elasticsearch 的管理员凭证放在插件中。合理的生产设计是由内部 API 进行身份认证和权限控制，必要时通过短期授权 URL 上传文件。

# **六、我还想确认一个关键细节**

你说 Embedding 是在 Elasticsearch 生