flowchart TB

%% =========================
%% 离线阶段：知识构建
%% =========================
subgraph OFFLINE["🧱 Offline Knowledge Construction"]
    direction TB

    A1["📄 Markdown 文档<br/>文件结构 + 符号"]
    A2["✂️ 文档分块<br/>(Structure-aware Chunking)"]
    A3["🧠 DeepSeek v3<br/>整合 · 去重 · 归并"]
    A4["🧩 LangChain Schema<br/>结构化节点"]

    A5["🕸️ Neo4j 图数据库<br/>节点 / 边 / 元数据"]
    A6["🏘️ 社区划分<br/>(Community Detection)"]
    A7["📇 图索引构建"]

    A8["🧮 BGE-M3<br/>节点文本向量化"]
    A9["📦 Milvus<br/>向量数据库"]

    A1 --> A2 --> A3 --> A4
    A4 --> A5 --> A6 --> A7
    A4 --> A8 --> A9
end

%% =========================
%% 在线阶段：检索与生成
%% =========================
subgraph ONLINE["⚡ Online Retrieval & Generation"]
    direction TB

    Q1["❓ 用户问题"]
    Q2["⚙️ 查询解析"]
    Q3{"🔀 检索模式选择"}

    %% 局部检索
    subgraph LOCAL["📌 局部检索模式"]
        L1["📊 BM25 关键词检索"]
        L2["📐 语义相似度检索<br/>(Milvus)"]
        L3["⚖️ 混合检索融合"]
        L4["🧠 相关节点"]
        L5["🔗 节点邻居"]
        L6["🏘️ 所属社区信息"]
    end

    %% 全局检索
    subgraph GLOBAL["🌍 全局检索模式"]
        G1["📊 混合检索"]
        G2["🏘️ Top-K 社区召回"]
        G3["🧠 DeepSeek v3<br/>社区级摘要"]
    end

    %% 回答生成
    R1["🧠 检索信息汇总"]
    R2["🧩 Prompt 工程<br/>任务描述 · 正反示例"]
    R3["🧠 DeepSeek v3<br/>最终回答生成"]

    Q1 --> Q2 --> Q3
    Q3 -->|局部| L1
    Q3 -->|全局| G1

    L1 --> L3
    L2 --> L3
    L3 --> L4 --> L5 --> L6 --> R1

    G1 --> G2 --> G3 --> R1

    R1 --> R2 --> R3
end

%% =========================
%% 样式定义（颜色）
%% =========================
classDef doc fill:#E3F2FD,stroke:#1E88E5,stroke-width:2px
classDef llm fill:#E8F5E9,stroke:#43A047,stroke-width:2px
classDef graph fill:#FFF3E0,stroke:#FB8C00,stroke-width:2px
classDef vector fill:#F3E5F5,stroke:#8E24AA,stroke-width:2px
classDef query fill:#FCE4EC,stroke:#D81B60,stroke-width:2px
classDef output fill:#E0F2F1,stroke:#00897B,stroke-width:2px

class A1,A2,A4 doc
class A3,A8,G3,R3 llm
class A5,A6,A7,L5,L6 graph
class A9,L2 vector
class Q1,Q2,Q3,L1,G1 query
class R1,R2 output
