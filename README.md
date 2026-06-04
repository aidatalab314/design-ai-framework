# Design AI Framework

以版控方式管理 AI 設計助手的 Prompt、Agent Spec、Schema 與 Evaluation，讓設計分析方法（Persona、CJM、競品分析、服務藍圖等）能透過 Multi-Agent 架構自動化執行。

## 子系統

| 子系統 | 說明 | 主要設計方法 |
|--------|------|------------|
| [product-design-assistant](./product-design-assistant/) | 商業產品設計分析 | Persona、Competitor Analysis、Customer Journey Map |
| [public-service-assistant](./public-service-assistant/) | 公共服務與政策設計 | Service Blueprint、Stakeholder Map、Policy Analysis |

## 目錄結構

```
design-ai-framework/
├── docs/
│   ├── roadmap.md           # 開發里程碑與進度
│   └── workflow-mapping.md  # Agent 架構與職責說明
│
├── product-design-assistant/
│   ├── agents/              # Core / Analysis / Search Agent Spec
│   ├── prompts/             # 產品設計專用 Prompt（預留）
│   ├── schemas/             # input.json / output.json
│   └── tests/               # 測試案例與 Evaluation Rubric
│
├── public-service-assistant/
│   ├── agents/              # Core / Analysis / Search Agent Spec
│   ├── prompts/             # 公共服務專用 Prompt（預留）
│   ├── schemas/             # input.json / output.json
│   └── tests/               # 測試案例與 Evaluation Rubric
│
└── shared/
    ├── prompt-library/      # 跨助手共用設計方法 Prompt
    ├── agent-templates/     # Agent 基礎模板（預留）
    ├── schemas/             # 共用 Schema（預留）
    └── evaluation/          # 評分基準模板
```

## Shared Prompt Library

目前已定義的設計方法：

| 方法 | 檔案 | 適用助手 |
|------|------|---------|
| Persona 使用者輪廓 | [persona.md](./shared/prompt-library/persona.md) | product |
| Competitor Analysis | [competitor-analysis.md](./shared/prompt-library/competitor-analysis.md) | product |
| Customer Journey Map | [customer-journey-map.md](./shared/prompt-library/customer-journey-map.md) | product |
| Service Blueprint | [service-blueprint.md](./shared/prompt-library/service-blueprint.md) | public-service |
| Stakeholder Map | [stakeholder-map.md](./shared/prompt-library/stakeholder-map.md) | public-service |
| Policy Analysis | [policy-analysis.md](./shared/prompt-library/policy-analysis.md) | public-service |

## Agent 架構

每個子系統由三個 Agent 協作：

```
使用者輸入
    │
    ▼
Core Agent          ← 理解需求、協調分析方向、彙整輸出
    │
    ├── Analysis Agent  ← 執行設計方法（Prompt Library）
    └── Search Agent    ← 查詢外部資料（市場/法規/案例）
```

## 開發進度

詳見 [docs/roadmap.md](./docs/roadmap.md)

| 里程碑 | 狀態 |
|--------|------|
| 1.1 product-design-assistant Agent Spec | ✅ 完成 |
| 1.2 public-service-assistant Agent Spec | ✅ 完成 |
| 1.3 Input / Output Schema | ✅ 完成 |
| 1.4 Evaluation Rubric | 進行中 |
| 1.5 第一輪測試 | 待開始 |

## 版本紀錄

詳見 [CHANGELOG.md](./CHANGELOG.md)
