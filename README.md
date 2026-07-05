# 未定点

> 以接受美学"未定点"（Unbestimmtheitsstellen）为理论根基的写作助手。
> 贯穿写前定调 → 写中诊断 → 写后分析全流程。

---

## 架构

```mermaid
flowchart LR
    A(["你想写什么？"]) --> B[写前定调]
    B --> D[.writing-companion/INTENT.md]
    D --> E[写中诊断]
    E --> F[写后分析]
    
    subgraph S1 [Stage 1]
        B --> B1[登记核心意图]
        B --> B2[登记读者预期]
    end
    
    subgraph S2 [Stage 2]
        E --> E1[检查逻辑连贯性]
        E --> E2[检查材料适配度]
        E --> E3[检查意图一致性]
    end
    
    subgraph S3 [Stage 3]
        F --> F1[隐含作者分析]
        F --> F2[隐含读者分析]
        F --> F3[期待视野分析]
        F --> F4[闪光点识别]
        F --> F5[意图对比]
    end
    
    style A fill:#1a1a2e,stroke:#e94560,color:#fff
    style B fill:#16213e,stroke:#e94560,color:#fff
    style D fill:#0f3460,stroke:#e94560,color:#fff
    style E fill:#16213e,stroke:#e94560,color:#fff
    style F fill:#16213e,stroke:#e94560,color:#fff
```

---

## 快速开始

### 安装

```bash
git clone https://github.com/li2990555-pixel/weidingdian.git
mkdir -p ~/.claude/skills
ln -s "$(pwd)/weidingdian" ~/.claude/skills/weidingdian
```

### 使用

```mermaid
sequenceDiagram
    actor U as 你
    participant S as 未定点
    participant F as .writing-companion/
    
    U->>S: "我想写一篇关于XXX的文章"
    S->>U: 想写什么？用一段话说说
    U->>S: (描述想法)
    S->>U: 希望读者看完后有什么感受？
    U->>S: (描述预期)
    S->>F: 写入 INTENT.md
    Note over U,S: 写作进行中...
    U->>S: "帮我看看这段"
    S->>U: (诊断反馈，最多2个问题)
    Note over U,S: 写作完成
    U->>S: "写完了，帮我分析一下"
    par 三维分析
        S->>S: 隐含作者分析
        S->>S: 隐含读者分析
        S->>S: 期待视野分析
    end
    S->>U: (完整分析报告 + 闪光点 + 意图对比)
    S->>U: 要保存到文件吗？
```

### 触发方式

| 方式 | 说法 | 效果 |
|------|------|------|
| 自动触发 | "我想写一篇关于XXX的文章" | 进入 Stage 1 写前定调 |
| 手动调用 | `/weidingdian` | 进入 Stage 1 写前定调 |
| 写中诊断 | "帮我看看这段" / "这段怎么样？" | 进入 Stage 2 诊断 |
| 写后分析 | "写完了，帮我分析一下" | 进入 Stage 3 全面分析 |

---

## 三阶段工作流

### Stage 1：写前定调

写作开始前，skill 用对话引导你登记两条核心信息：

```mermaid
flowchart TD
    Q1["想写一篇什么样的文章？<br/>用一段话说说"] --> A1[用户描述核心意图]
    A1 --> Q2["希望读者看完后<br/>有什么感觉/认知变化？"]
    Q2 --> A2[用户描述预期体验]
    A2 --> W[写入 INTENT.md]
    W --> D["好了，写吧。<br/>写的过程中随时可以找我看看"]
    
    style Q1 fill:#1a1a2e,stroke:#e94560,color:#fff
    style Q2 fill:#1a1a2e,stroke:#e94560,color:#fff
    style W fill:#0f3460,stroke:#53d769,color:#fff
    style D fill:#16213e,stroke:#53d769,color:#fff
```

> 没想清楚也没关系，记录模糊版本，后面随时可以改。

---

### Stage 2：写中诊断

当你在写作中粘贴内容并询问时，skill 先确认你的意图，然后从三个角度诊断：

```mermaid
flowchart LR
    P[粘贴内容 + "帮我看看"] --> C{需要我<br/>看看这段吗？}
    C -->|确认| L[逻辑连贯性]
    C -->|取消| X[继续写作]
    L --> M[材料适配度]
    M --> I[意图一致性<br/>需 INTENT.md]
    
    L -.-> D1[论证链条是否完整]
    M -.-> D2[论据是否支撑论点]
    I -.-> D3[是否与写前意图一致]
    
    style P fill:#1a1a2e,stroke:#e94560,color:#fff
    style C fill:#16213e,stroke:#e94560,color:#fff
    style X fill:#1a1a2e,stroke:#666,color:#666
```

每次至多指出 **2 个问题**。不说"这里错了"，说"从A到B的论证似乎缺了一步"。

---

### Stage 3：写后分析

分析报告直接输出在对话中，可选保存到文件：

```mermaid
flowchart TD
    TRIG["写完了 / 帮我分析一下"] --> PARA[并行分析三个维度]
    
    subgraph SUB [Subagent 并行分析]
        AUTH[隐含作者分析<br/>语气 · 出场 · 价值观] --> SUM
        READ[隐含读者分析<br/>知识预设 · 读者位置] --> SUM
        HORI[期待视野分析<br/>期待建立 · 兑现 · 落差] --> SUM
    end
    
    SUM[主 Agent 汇总] --> SPOT[闪光点识别<br/>修辞 · 密度 · 情感 · 结构]
    SPOT --> COMP[意图对比<br/>想写的 vs 写出来的]
    COMP --> OUT[对话输出分析报告]
    OUT --> SAVE[保存到文件？]
    SAVE -->|确认| FILE[.writing-companion/SESSIONS/]
    
    style TRIG fill:#1a1a2e,stroke:#e94560,color:#fff
    style SUM fill:#16213e,stroke:#f5a623,color:#fff
    style OUT fill:#0f3460,stroke:#53d769,color:#fff
```

#### 输出结构

```
一句话定调          →  全文概括
隐含作者分析        →  文本投射了什么作者形象
隐含读者分析        →  文章预设了什么样的读者
期待视野分析        →  标题/开头建立的期待兑现了吗？
闪光点（2-4个）      →  修辞 · 密度 · 情感 · 结构高点
意图对比            →  你当初说想写X，但读下来感觉更像Y
```

---

## 数据存储

```mermaid
flowchart LR
    subgraph DIR [工作目录]
        DIR_W[.writing-companion/]
    end
    
    subgraph FILES [文件结构]
        INT[INTENT.md<br/>写前登记的写作意图]
        SES[SESSIONS/<br/>分析报告存档]
    end
    
    DIR_W --> INT
    DIR_W --> SES
    
    style DIR fill:#1a1a2e,stroke:#e94560,color:#fff
    style FILES fill:#16213e,stroke:#53d769,color:#fff
```

纯 Markdown，可直接手动修改。目录不存在时所有功能自动降级运行。

---

## 设计历程

```mermaid
timeline
    title 产品开发流程
    pm-brainstorm : 三方案发散<br/>选定深度版
    pm-clarify : 四个需求细化<br/>写前/写中/写后/存储
    pm-skill-design : 架构设计<br/>工具 · 对话流 · 输出
    pm-mvp : MVP 范围确认
    SKILL.md 开发 : 可运行的 skill 文件
    PRD : 完整产品需求文档
```

---

## 许可

MIT
