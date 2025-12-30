flowchart TB
    %% ========== 数据准备阶段 ==========
    subgraph A["📄 文档处理与知识构建"]
        A1["📂 Markdown 文档<br/>文件结构 + 符号分块"]
        A2["🧠 DeepSeek v3<br/>内容整合 & 去重"]
        A3["🧩 LangChain Schema<br/>结构化节点"]
        A4["🕸️ Neo4j<br/>节点图存储"]
        A5["🧠 社区划分<br/>(Community Detection)"]
        A6["📇 图索引构建"]
        A7["🧮 BGE-M3<br/>节点向量化"]
        A8["📦 Milvus<br/>向量存储"]
    end

    %% ========== 查询阶段 ==========
    subgraph B["🔍 查询与检索阶段"]
        B1["❓ 用户问题"]
        B2["⚙️ 查询解析"]
        B3["🔀 检索模式判断<br/>(局部 / 全局)"]
    end

    %% ========== 局部检索 ==========
    subgraph C["📌 局部检索模式"]
        C1["📊 BM25 关键词检索"]
        C2["📐 语义相似度检索<br/>(Milvus)"]
        C3["⚖️ 混合检索融合"]
        C4["🧠 相关节点"]
        C5["🔗 节点邻居"]
        C6["🏘️ 所属社区信息"]
    end

    %% ========== 全局检索 ==========
    subgraph D["🌍 全局检索模式"]
        D1["📊 BM25 + 向量检索"]
        D2["🏘️ Top-K 社区召回"]
        D3["🧠 DeepSeek v3<br/>社区级摘要"]
    end

    %% ========== 回答生成 ==========
    subgraph E["✍️ 回答生成"]
        E1["🧠 检索信息汇总"]
        E2["🧩 Prompt 工程<br/>任务描述 / 正反例"]
        E3["🧠 DeepSeek v3<br/>最终回答生成"]
    end

    %% ========== 流向 ==========
    A1 --> A2 --> A3 --> A4
    A4 --> A5 --> A6
    A3 --> A7 --> A8

    B1 --> B2 --> B3
    B3 -->|局部| C1
    B3 -->|全局| D1

    C1 --> C3
    C2 --> C3
    C3 --> C4 --> C5 --> C6 --> E1

    D1 --> D2 --> D3 --> E1

    E1 --> E2 --> E3

    %% ========== 样式 ==========
    classDef data fill:#E3F2FD,stroke:#1E88E5,stroke-width:2px
    classDef model fill:#E8F5E9,stroke:#43A047,stroke-width:2px
    classDef graph fill:#FFF3E0,stroke:#FB8C00,stroke-width:2px
    classDef vector fill:#F3E5F5,stroke:#8E24AA,stroke-width:2px
    classDef query fill:#FCE4EC,stroke:#D81B60,stroke-width:2px
    classDef output fill:#E0F2F1,stroke:#00897B,stroke-width:2px

    class A1,A3 data
    class A2,A7,D3,E3 model
    class A4,A5,A6,C5,C6 graph
    class A8,C2 vector
    class B1,B2,B3,C1,D1 query
    class E1,E2 output
