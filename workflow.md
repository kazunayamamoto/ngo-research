# Workflow

## 1. Intake

Identify what the user gave you:
- A flat list of names → go straight to dedup pass.
- Raw article text/corpus → first extract candidate individual/organization names mentioned in the context of the 17 target themes (see SKILL.md theme list), then dedup.
- An open-ended request ("find NGOs working on X") → run 3-5 discovery searches first (e.g. "X 団体 日本", "X NPO 支援", "X 一般社団法人") to build a candidate list, then proceed.
- An existing table to verify/expand → treat existing rows as needing re-verification against primary sources rather than trusted as-is; flag any cells you can't independently confirm.

## 2. Dedup pass (before any research)

- Normalize names: strip legal-form prefixes/suffixes (NPO法人, 特定非営利活動法人, 一般社団法人, 公益財団法人) when comparing for duplicates.
- Group obvious variants (same org, different legal-name formatting).
- Decide branch handling: national HQ + regional branch = separate rows only if they have independent representatives/activities documented, or if the user explicitly wants them separate. Otherwise merge and note both scopes in 活動内容.
- State your merge/split decisions to the user in one short paragraph before the table (which names were combined, which kept separate and why).

## 3. Source-tiered research per organization

For each row, search in this order and stop once 団体構造/設立年月/代表人 are confirmed or you've exhausted reasonable options:

1. 内閣府NPO法人ポータル (npo-homepage.go.jp) or the relevant prefectural NPO portal — legal status, founding date, representative for registered NPO法人.
2. 国税庁法人番号公表サイト — confirms legal entity existence/name.
3. Organization's own site: 沿革 / 概要 / about / ミッション pages.
4. Wikipedia (ja).
5. News coverage (prioritize named national newspapers and trade press over blogs).
6. For obscure local/regional groups only, additionally check: local newspaper archives, city/prefecture 男女共同参画センター registered-group directories, NWEC 団体データベース, WAN (wan.or.jp) 団体データベース, relevant change.org petition 賛同団体 lists, and the org's own Instagram/X (for follower counts, with retrieval date).

Batch large lists: for 15+ organizations, split into (a) national/well-documented orgs and (b) local/obscure orgs, and consider launching each as a separate extended/background research task so the obscure batch gets adequate search depth rather than being rushed.

## 4. Table assembly

- One single Markdown table, all rows, 17 columns in the fixed order from `schema.md`.
- Every cell filled (不明 / 該当なし / 〜（推定）— never blank).
- Keep 活動趣旨 and 活動内容 to ~2 sentences each; don't pad.

## 5. Caveats section (mandatory, after the table)

Cover:
- Which rows are majority-（推定）and why (e.g., only found via a signatory list).
- Any name-ambiguity resolutions made (see schema.md).
- Retrieval dates for any follower counts.
- Any recommended next steps for filling remaining 不明 cells (e.g., "confirm via direct outreach" or "check prefectural registry X").

## 6. Delivery

- Default: present as an artifact/markdown in the conversation.
- If the user asks for Google Drive/Docs output, use the Google Drive create_file tool with `contentMimeType: text/markdown` to produce an editable Google Doc, and share the resulting link.
- If the user wants incremental updates (adding more orgs later), keep the same column order and merge logic so new batches are directly appendable to prior tables.
