# Prompt: Customer Journey Map (CJM) 使用者旅程分析

## 適用情境

需要可視化使用者完整使用歷程，找出關鍵接觸點與情緒落差，識別優化優先點。

## 提示詞

```
根據以下產品/服務情境與指定 Persona，建立使用者旅程地圖。

【目標產品/服務】
{context}

【目標 Persona】
{persona}（若無，根據情境推斷主要使用者類型）

【補充資料】（若有）
{search_data}

請依以下結構完成旅程地圖：

**旅程範圍定義**
- 起點：[使用者意識到需求的時刻]
- 終點：[目標行動完成後的時刻]
- 旅程總階段數：建議 4-6 個階段

**各階段分析**
對每個階段完成以下欄位：

1. **階段名稱** — 使用動詞短語（例：發現需求、比較選項、完成購買）
2. **使用者行動** — 這個階段使用者做了什麼（最多 3 個動作）
3. **接觸點（Touchpoints）** — 使用者與產品/品牌的互動管道
4. **情緒狀態** — 評分 1-5（1=非常沮喪, 5=非常滿意）＋情緒描述
5. **思考（Thinking）** — 使用者心中的疑問或考量
6. **痛點** — 這個階段的阻礙或挫折
7. **機會點** — 可以改善體驗的設計介入

**跨階段分析**
- 情緒最低點（Moment of Truth / Pain）：哪個階段情緒最低？原因？
- 關鍵決策點：哪個階段最影響使用者是否繼續？
- 前三大優化優先點（依影響力排序）

若某階段資訊不足以完成分析，標記「需補充：[說明]」。
```

## 輸出 Schema

```json
{
  "persona_reference": "",
  "journey_scope": {
    "start": "",
    "end": "",
    "total_stages": 0
  },
  "stages": [
    {
      "stage_name": "",
      "user_actions": [""],
      "touchpoints": [""],
      "emotion_score": 0,
      "emotion_description": "",
      "thinking": [""],
      "pain_points": [""],
      "opportunities": [""]
    }
  ],
  "cross_stage_insights": {
    "lowest_emotion_stage": "",
    "lowest_emotion_reason": "",
    "key_decision_stage": "",
    "top_optimization_priorities": [
      {
        "priority": 1,
        "stage": "",
        "action": "",
        "expected_impact": ""
      }
    ]
  }
}
```

## 品質標準

- 旅程階段 4-6 個（不超過 6 個）
- 每個階段至少 1 個痛點與 1 個機會點
- 跨階段分析必須包含前 3 個優化優先點

## 版本

| 版本 | 日期 | 說明 |
|------|------|------|
| v0.1 | 2026-06-04 | 初版 |
