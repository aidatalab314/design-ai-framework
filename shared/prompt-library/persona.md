# Prompt: Persona 使用者輪廓建立

## 適用情境

需要建立具體使用者輪廓，以對齊設計決策的對象與目標。

## 提示詞

```
根據以下產品/服務情境，建立 2-3 個具代表性的使用者 Persona。

【輸入情境】
{context}

【外部資料參考】（若有）
{search_data}

每個 Persona 需包含以下維度：

1. **基本資料**
   - 虛構姓名、年齡、職業、居住地
   - 收入範圍（若與產品相關）

2. **行為特徵**
   - 日常使用情境（何時、何地、如何使用類似產品）
   - 科技使用習慣（設備、App 使用頻率）

3. **動機與目標**
   - 使用產品的主要目標（Functional / Emotional / Social）
   - 決策驅動因素

4. **痛點與挫折**
   - 現有解決方案的缺口
   - 使用過程中的阻礙

5. **設計機會點**
   - 針對此 Persona 最有潛力的功能方向
   - 需要避免的設計陷阱

輸出格式：每個 Persona 為獨立區塊，標題為「Persona [編號]: [虛構名稱]」。
若某維度資訊不足，標記「需補充：[說明需要哪些資訊]」。
```

## 輸出 Schema

```json
{
  "personas": [
    {
      "id": "persona_1",
      "name": "虛構姓名",
      "demographics": {
        "age": 0,
        "occupation": "",
        "location": "",
        "income_range": ""
      },
      "behaviors": {
        "usage_context": "",
        "tech_habits": ""
      },
      "motivations": {
        "functional": "",
        "emotional": "",
        "social": ""
      },
      "pain_points": [""],
      "design_opportunities": [""],
      "design_warnings": [""]
    }
  ]
}
```

## 品質標準

- 每個 Persona 的痛點至少 2 條
- 設計機會點至少 1 條，需具體可行動
- Persona 之間需具差異性（不應是同一類型的變體）

## 版本

| 版本 | 日期 | 說明 |
|------|------|------|
| v0.1 | 2026-06-04 | 初版 |
