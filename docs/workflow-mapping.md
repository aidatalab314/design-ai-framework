# Workflow Mapping

## 整體架構關係

```
使用者輸入
    │
    ▼
┌─────────────────────────────────┐
│         Core Agent              │
│  - 理解需求、決定分析方向        │
└────────────┬────────────────────┘
             │
     ┌───────┴────────┐
     ▼                ▼
Analysis Agent    Search Agent
  - 執行設計方法    - 查詢外部資料
  - PESTEL / Persona / CJM 等
     │                │
     └───────┬────────┘
             ▼
┌─────────────────────────────────┐
│         Output Schema           │
│  - 結構化產出 / Markdown Report │
└─────────────────────────────────┘
```

## Agent 職責說明

### Core Agent
- 接收使用者需求
- 判斷適用的設計方法
- 協調 Analysis Agent 與 Search Agent
- 彙整最終輸出

### Analysis Agent
- 執行指定設計分析框架
- 依據 Prompt Library 中的方法論操作
- 輸出符合 Schema 的分析結果

### Search Agent
- 查詢市場資料、法規、案例
- 補充 Analysis Agent 所需背景資訊

## 小助手差異

| | product-design-assistant | public-service-assistant |
|--|--|--|
| 主要使用情境 | 商業產品設計 | 公共服務設計 |
| 核心方法 | Competitor、Persona、CJM | Service Design、Policy Analysis |
| 輸出格式 | 產品規格 / 設計提案 | 服務藍圖 / 政策建議 |
