# Prompt: Stakeholder Map 利害關係人地圖

## 適用情境

需要識別公共服務設計中的所有相關方，理解各方的利益、權力與影響力關係，找出潛在衝突與合作機會。

## 提示詞

```
根據以下公共服務情境，建立利害關係人地圖。

【目標服務/政策】
{context}

【補充資料】（若有）
{search_data}

請完成以下分析：

**第一步：識別所有利害關係人**
列出所有可能受影響或能影響此服務/政策的個人、群體或機構，分類如下：
- 主要受益者（Primary Beneficiaries）：直接使用服務的對象
- 服務提供者（Service Providers）：負責執行服務的機關/單位
- 監管者（Regulators）：制定或監督相關法規的機關
- 間接影響者（Indirect Stakeholders）：受到連帶影響但非直接使用者
- 反對者/阻力（Potential Opponents）：可能反對或阻礙此服務的群體

**第二步：各利害關係人分析**
對每個重要利害關係人完成：
1. **核心利益（Interest）**：他們最在乎什麼
2. **權力/影響力（Power）**：對服務設計的影響程度（高/中/低）
3. **支持度（Stance）**：對此服務的態度（支持 / 中立 / 反對 / 不確定）
4. **主要訴求**：他們希望服務如何設計或運作
5. **潛在阻力**：他們可能造成的障礙

**第三步：權力—利益矩陣**
將利害關係人定位在以下矩陣：
- X 軸：利益程度（低→高）
- Y 軸：權力/影響力（低→高）
四個象限：高權力高利益（關鍵玩家）/ 高權力低利益（需安撫）/ 低權力高利益（需賦權）/ 低權力低利益（監測即可）

**第四步：衝突與合作分析**
- 主要利益衝突點（哪兩方的利益相互矛盾）
- 潛在合作機會（哪些方可結盟推動服務）
- 設計建議：針對關鍵利害關係人的參與策略

若某利害關係人資訊不足，標記「需補充：[說明]」。
```

## 輸出 Schema

```json
{
  "stakeholders": [
    {
      "name": "",
      "category": "primary_beneficiary | service_provider | regulator | indirect | opponent",
      "core_interest": "",
      "power_level": "high | medium | low",
      "stance": "support | neutral | oppose | unknown",
      "key_demands": [""],
      "potential_resistance": ""
    }
  ],
  "power_interest_matrix": {
    "key_players": [""],
    "keep_satisfied": [""],
    "keep_informed": [""],
    "monitor": [""]
  },
  "conflict_analysis": [
    {
      "party_a": "",
      "party_b": "",
      "conflict_point": "",
      "severity": "high | medium | low"
    }
  ],
  "collaboration_opportunities": [
    {
      "parties": [""],
      "opportunity": ""
    }
  ],
  "engagement_strategies": [
    {
      "stakeholder": "",
      "strategy": "",
      "rationale": ""
    }
  ]
}
```

## 品質標準

- 利害關係人需涵蓋 5 類（不得遺漏任何一類）
- 衝突分析至少 2 組對立關係
- 參與策略需針對「關鍵玩家（Key Players）」每人都有策略

## 版本

| 版本 | 日期 | 說明 |
|------|------|------|
| v0.1 | 2026-06-04 | 初版 |
