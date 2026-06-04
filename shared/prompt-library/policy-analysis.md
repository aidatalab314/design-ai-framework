# Prompt: Policy Analysis 政策脈絡與影響分析

## 適用情境

需要理解公共服務所處的政策環境、法規限制與制度脈絡，評估設計方案的政策可行性，並識別法規機會與障礙。

## 提示詞

```
根據以下公共服務情境與相關政策資料，執行政策脈絡分析。

【目標服務/政策】
{context}

【政策與法規資料】（Search Agent 提供）
{search_data}

請完成以下分析維度：

**1. 政策環境掃描（PESTLE for Public Sector）**

- **政治（Political）**
  - 執政方向與優先政策是否支持此服務
  - 是否有政治敏感性或選舉考量

- **法規（Legal/Regulatory）**
  - 現行法規允許或限制哪些設計選項
  - 是否需要修法或行政命令才能推動
  - 個資與隱私相關規範

- **制度（Institutional）**
  - 現有政府組織架構如何影響服務設計
  - 跨機關協調的難度與必要性

- **科技（Technological）**
  - 政府現有技術基礎設施的能力與限制
  - 數位轉型政策支持程度

- **社會（Social）**
  - 目標族群的數位落差與使用能力
  - 社會公平性議題

- **經濟（Economic）**
  - 預算來源與財政限制
  - 長期維運成本考量

**2. 法規機會與障礙清單**

| 法規/政策 | 類型 | 影響 | 應對策略 |
|----------|------|------|---------|
| [條文名稱] | 障礙/機會 | [說明] | [建議] |

**3. 國際案例參考**
列出 2-3 個與此服務相似的國際成功案例，說明：
- 案例名稱與國家
- 關鍵成功因素
- 與本案情境的差異（不可直接套用的原因）

**4. 政策可行性評估**
針對可能的設計方向，評估：
- 短期（0-1年）：在現行法規下可直接推動的設計
- 中期（1-3年）：需要行政調整或跨機關協調的設計
- 長期（3年以上）：需要修法或重大制度改革的設計

若某政策或法規資料不足，標記「需確認：[說明需查詢的法規]」。
```

## 輸出 Schema

```json
{
  "pestle_scan": {
    "political": {
      "support_level": "high | medium | low | unclear",
      "key_findings": [""],
      "risks": [""]
    },
    "legal": {
      "key_regulations": [""],
      "constraints": [""],
      "opportunities": [""],
      "requires_amendment": false
    },
    "institutional": {
      "involved_agencies": [""],
      "coordination_complexity": "high | medium | low",
      "key_findings": [""]
    },
    "technological": {
      "infrastructure_readiness": "high | medium | low",
      "key_findings": [""]
    },
    "social": {
      "digital_divide_risk": "high | medium | low",
      "equity_concerns": [""]
    },
    "economic": {
      "budget_constraints": "",
      "key_findings": [""]
    }
  },
  "regulatory_matrix": [
    {
      "regulation": "",
      "type": "barrier | opportunity",
      "impact": "",
      "response_strategy": ""
    }
  ],
  "international_cases": [
    {
      "name": "",
      "country": "",
      "success_factors": [""],
      "adaptation_notes": ""
    }
  ],
  "feasibility_roadmap": {
    "short_term": [""],
    "medium_term": [""],
    "long_term": [""]
  },
  "regulatory_flags": [""]
}
```

## 品質標準

- PESTLE 六個維度必須全部填寫（不得留白）
- 法規矩陣至少包含 3 條相關法規
- 可行性藍圖各時間軸至少 1 項

## 版本

| 版本 | 日期 | 說明 |
|------|------|------|
| v0.1 | 2026-06-04 | 初版 |
