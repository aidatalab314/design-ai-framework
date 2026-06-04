# Changelog

## [0.2.0] — 2026-06-04

### 新增
- `public-service-assistant` 完整初版
  - Agent Spec：Core Agent、Analysis Agent、Search Agent
  - Input / Output Schema（含 `regulatory_flags`、`feasibility_horizon` 欄位）
  - 測試案例：補助申辦數位化（三機關協作情境）
- Shared Prompt Library 公共服務方法
  - `service-blueprint.md`：前/後台五軌道，含可及性缺口維度
  - `stakeholder-map.md`：五類利害關係人 + 權力利益矩陣
  - `policy-analysis.md`：公部門 PESTLE + 法規矩陣 + 短/中/長期可行性藍圖
- `shared/evaluation/rubric-template.md`：共用評分基準（含各 assistant 擴充維度）

### 里程碑
- ✅ 1.2 public-service-assistant 初版 Prompt & Agent Spec
- ✅ 1.3 Input / Output Schema（兩個 assistant 皆完成）
- 進行中 1.4 Evaluation Rubric

---

## [0.1.0] — 2026-06-04

### 新增
- 專案基礎架構建立：目錄結構、`docs/roadmap.md`、`docs/workflow-mapping.md`
- `product-design-assistant` 完整初版
  - Agent Spec：Core Agent、Analysis Agent、Search Agent
  - Input / Output Schema
  - 測試案例：外送平台功能優化
- Shared Prompt Library 商業產品方法
  - `persona.md`：使用者輪廓建立
  - `competitor-analysis.md`：競品比較分析
  - `customer-journey-map.md`：使用者旅程分析

### 里程碑
- ✅ 1.1 product-design-assistant 初版 Prompt & Agent Spec
- ✅ 1.3 Input / Output Schema（product-design-assistant）
