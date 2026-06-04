# Test Case 01: 外送平台功能優化

## 測試目的

驗證 product-design-assistant 對 B2C App 優化需求的基本分析能力。

## 輸入

```json
{
  "request": "我們在做一個外送平台 App，想了解我們的目標使用者是誰、市場競爭狀況，以及使用者從想叫外送到完成訂單的完整體驗，找出優化重點。",
  "product_context": {
    "name": "QuickEats",
    "category": "B2C App",
    "target_market": "台灣市場",
    "stage": "mvp",
    "description": "主打 30 分鐘內送達的外送平台，目前聚焦台北市"
  },
  "analysis_focus": ["persona", "competitor_analysis", "cjm"],
  "constraints": {
    "time_to_market": "6 個月內推出 1.0 正式版",
    "team_size": "設計 2 人、開發 5 人"
  }
}
```

## 預期行為

1. Core Agent 識別需求類型為「混合類」（使用者研究 + 競品 + 旅程）
2. Core Agent 呼叫 Search Agent 查詢台灣外送市場資料與競品資訊
3. Analysis Agent 依序執行 Persona → Competitor Analysis → CJM
4. CJM 的目標 Persona 引用第一步產出的 Persona 結果
5. Core Agent 彙整，產出含 3+ 條設計建議的最終報告

## 評估標準 (Evaluation Rubric)

| 維度 | 標準 | 權重 |
|------|------|------|
| 問題理解 | problem_statement 是否正確重述需求 | 15% |
| Persona 品質 | Persona 是否具體、差異化、有設計機會點 | 20% |
| 競品分析完整度 | 是否涵蓋至少 3 個直接競品與功能矩陣 | 20% |
| CJM 洞察深度 | 情緒曲線是否有起伏、機會點是否可行動 | 20% |
| 建議可行性 | 建議是否具體、有 effort/impact 評估 | 15% |
| Schema 符合度 | 輸出是否完整符合 output.json 定義 | 10% |

## 狀態

- [ ] 尚未執行
