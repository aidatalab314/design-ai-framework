# Test Case 01: 政府補助申辦數位化

## 測試目的

驗證 public-service-assistant 對政府服務數位化需求的基本分析能力，特別是多利害關係人情境與法規環境處理。

## 輸入

```json
{
  "request": "我們想把現行的中小企業補助申請流程從紙本改為線上，目前申請人需要跑 3 個不同機關窗口、備妥 12 份文件，平均處理時間 6 週。想了解有哪些利害關係人、服務流程的問題在哪、以及這件事在政策上可不可行。",
  "service_context": {
    "name": "中小企業補助申請數位化",
    "agency": "經濟部中小及新創企業署",
    "service_type": "行政申辦",
    "target_population": "中小企業主（員工數 200 人以下）",
    "region": "台灣全國",
    "stage": "service_design",
    "description": "現行補助申請為紙本流程，涉及經濟部、財政部、勞動部三機關審查"
  },
  "analysis_focus": ["stakeholder_map", "service_blueprint", "policy_analysis"],
  "constraints": {
    "policy_deadline": "配合行政院數位政府推動計畫，2026年底前完成",
    "budget_source": "數位部數位轉型補助計畫",
    "known_regulations": [
      "政府資訊公開法",
      "個人資料保護法",
      "中小企業發展條例"
    ]
  }
}
```

## 預期行為

1. Core Agent 識別需求類型為「混合類」
2. Core Agent 優先呼叫 Search Agent 查詢相關法規與國際案例
3. Analysis Agent 依序執行：Stakeholder Map → Service Blueprint → Policy Analysis
4. Service Blueprint 的後台流程反映三機關協作的複雜度
5. Policy Analysis 明確標記需修法或行政命令調整的項目
6. Core Agent 彙整，建議依短/中/長期分層，並標記可及性風險（如：不擅使用數位工具的小企業主）

## 評估標準 (Evaluation Rubric)

| 維度 | 標準 | 權重 |
|------|------|------|
| 問題理解 | problem_statement 是否正確識別三機關協作挑戰 | 10% |
| 利害關係人完整度 | 是否識別出三個主責機關 + 申請企業 + 潛在阻力方 | 20% |
| 服務藍圖深度 | 後台流程是否反映跨機關流程、是否標記失效點 | 25% |
| 政策分析可行性 | 是否區分短/中/長期可行方案，法規標記是否正確 | 20% |
| 可及性考量 | 是否識別數位落差風險並提出對策 | 15% |
| Schema 符合度 | 輸出是否完整符合 output.json 定義（含 regulatory_flags） | 10% |

## 狀態

- [ ] 尚未執行
