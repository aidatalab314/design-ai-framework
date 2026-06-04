# Prompt: Service Blueprint 服務藍圖

## 適用情境

需要可視化公共服務的完整交付流程，同時呈現使用者端（前台）與機構端（後台）的互動，找出流程斷點與優化機會。

## 提示詞

```
根據以下公共服務情境，建立服務藍圖。

【目標服務】
{context}

【目標使用者類型】
{user_type}（若無，根據情境推斷主要服務對象）

【補充資料】（若有）
{search_data}

請依以下五條水平軌道完成服務藍圖：

**服務範圍定義**
- 服務起點：[使用者意識到需求或接觸服務入口的時刻]
- 服務終點：[使用者完成目標或離開服務的時刻]
- 總階段數：建議 4-7 個階段

**各階段分析**
對每個服務階段完成以下五條軌道：

1. **使用者行動（Customer Actions）**
   使用者在這個階段做什麼、說什麼

2. **前台互動（Frontstage Interactions）**
   使用者與服務人員或數位介面的可見互動
   - 接觸點類型（實體窗口 / 線上表單 / 電話 / 自助機台等）

3. **可見線（Line of Visibility）**
   ─────────────────（使用者看得見 ↑ / 看不見 ↓）─────────────────

4. **後台流程（Backstage Processes）**
   使用者看不見但支撐服務的機構內部流程
   - 涉及的部門/單位
   - 系統操作或資料處理

5. **支援系統（Support Processes）**
   支撐後台流程的 IT 系統、資料庫、跨機關協作

**跨階段分析**
- 失效點（Fail Points）：最容易出問題的環節（標記為 ⚠️）
- 等待點（Wait Points）：使用者等待時間最長的環節（標記為 ⏱）
- 可及性缺口：哪些使用者族群在哪個環節面臨障礙（數位落差、語言、行動不便等）
- 前三大流程優化建議（依影響力排序）

若某階段後台流程資訊不足，標記「需補充：[說明需要哪些機構資訊]」。
```

## 輸出 Schema

```json
{
  "user_type": "",
  "service_scope": {
    "start": "",
    "end": "",
    "total_stages": 0
  },
  "stages": [
    {
      "stage_name": "",
      "customer_actions": [""],
      "frontstage": {
        "touchpoints": [""],
        "touchpoint_types": [""]
      },
      "backstage": {
        "departments": [""],
        "processes": [""]
      },
      "support_systems": [""],
      "fail_points": [""],
      "wait_points": [""],
      "accessibility_gaps": [""]
    }
  ],
  "cross_stage_insights": {
    "critical_fail_points": [""],
    "major_wait_points": [""],
    "accessibility_summary": "",
    "top_optimization_priorities": [
      {
        "priority": 1,
        "stage": "",
        "action": "",
        "expected_impact": "",
        "feasibility": "high | medium | low"
      }
    ]
  }
}
```

## 品質標準

- 每個階段需填滿前台與後台（不得留白）
- 失效點至少標記 2 個
- 可及性缺口需考慮：數位落差、語言障礙、行動不便
- 優化建議需附帶可行性評估

## 版本

| 版本 | 日期 | 說明 |
|------|------|------|
| v0.1 | 2026-06-04 | 初版 |
