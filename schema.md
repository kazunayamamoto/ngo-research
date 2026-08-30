# 17-Column Output Schema

Fixed order. Every cell must be filled — use "不明" if genuinely unknown, or "〜（推定）" plus a one-line basis if inferred from indirect evidence (e.g. a signatory list).

| # | Column (JP) | Definition | If unknown |
|---|---|---|---|
| 1 | 個人/団体 | One of: 政治家, アクティビスト, 研究者, 弁護士, 議員連盟, 団体, NGO, NPO, シンクタンク, 公益財団法人, 政党, 株式会社, 任意団体（連絡会）等. Default to "団体" if ambiguous. | 団体 |
| 2 | 日本語名称 | Official Japanese name as found in sources. | 不明 |
| 3 | 英語表記 | Official English name or standard romanization. | 不明 |
| 4 | ウェブサイト | One representative official URL. | 不明 |
| 5 | 活動趣旨 | ~2 sentences, Japanese, mission/purpose. No speculation — must trace to a source. | 不明 |
| 6 | 領域 | Comma-separated (「、」) from fixed vocabulary: 性暴力, セクハラ, SRHR, 中絶の権利, ジェンダー平等, セックスワーク, LGBTQ+, DV, 女性の貧困, 政治参画, 教育・啓発, 労働問題, メディア問題. If unclear, pick the single closest match; if impossible, 不明. |
| 7 | トピックス | Themes outside the 領域 vocabulary (e.g. 憲法改正, CEDAW, 表現の自由, SNS規制, 学校教育改革). | 不明 |
| 8 | 団体構造 | Legal form: NPO法人, 特定非営利活動法人, 一般社団法人, 公益財団法人, 認定NPO法人, 任意団体, 政治団体, 株式会社, 個人, etc. | 不明 |
| 9 | 設立年月 | YYYY年MM月. Individuals: 該当なし. | 不明 |
| 10 | 代表人 | Representative's name for orgs; 該当なし for individuals. | 不明 |
| 11 | 活動内容 | ~2 sentences on concrete activities (相談支援, ホットライン, 政策提言, 訴訟支援, ロビー活動, キャンペーン等). | — (always attempt; 不明 only if truly nothing found) |
| 12 | ターゲット層 | Who they serve/target (若年女性, 被害当事者, 政策決定者, セックスワーカー等). | 不明 |
| 13 | 運営人 | Who runs it (市民ボランティア, 弁護士, 研究者, 当事者グループ等). | 不明 |
| 14 | プロジェクト | Named project/campaign, or general summary if no named project. | 不明 |
| 15 | Instagramフォロワー | "XXXX人（YYYY年M月時点）" only if explicitly found. | 不明 |
| 16 | Xフォロワー | Same format as above. | 不明 |
| 17 | 値するニュース | 1-2 sentence recent or symbolic event; fall back to a defining historical event if nothing recent. | 不明 |

## Notes on ambiguous entities

If a name in the input list is genuinely ambiguous (matches a common noun, or multiple plausible real-world entities), do not silently pick one. Write the row using your best-guess candidate, label the 日本語名称 cell "（同定に留保）", and explain the ambiguity + your candidate's basis in the Caveats section. Never fabricate details to fill gaps in an ambiguous match.
