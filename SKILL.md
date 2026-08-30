---
name: jp-feminist-ngo-research
description: Research and compile structured 17-column Markdown tables of Japanese feminism / gender-equality individuals and organizations (性暴力撲滅, セクハラ対策, SRHR, 中絶の権利, ジェンダー平等, DV対策, LGBTQ+, セックスワーク, 女性の貧困, 政治参画, メディア表象, ハラスメント防止 etc.). Use this skill whenever the user asks to research, profile, catalog, or build a database/tracker of Japanese feminist or gender-equality NGOs, activists, or advocacy groups — including from a list of names, a set of articles, or an open-ended "find organizations working on X" request. Also use it when asked to verify, deduplicate, or expand an existing such table. Always consult this skill before starting this kind of research, even if the user doesn't say "skill" or name this file.
---

# Japanese Feminist / Gender-Equality NGO Research

Produces a rigorously-sourced, deduplicated, 17-column Markdown table profiling Japanese individuals and organizations working on feminism / gender-equality themes. Optimized for advocacy use (partnership mapping, outreach tracker seeding, landscape analysis).

## When to use this

- User pastes a list of organization/person names and wants them profiled.
- User pastes article text/links and wants organizations extracted from the corpus.
- User asks an open-ended question like "find NGOs working on [SRHR / DV / femicide / etc.] in Japan."
- User wants an existing table verified, deduplicated, or expanded with more organizations.

## Core principles (read before starting)

1. **Primary sources first, in this order**: (a) 内閣府NPO法人ポータル (https://www.npo-homepage.go.jp/) and prefectural NPO portals for legal status/founding date/representative, (b) 国税庁法人番号公表サイト for legal entity confirmation, (c) the organization's own site (沿革/概要/about page), (d) Wikipedia, (e) news coverage. Never skip straight to news/blog aggregation for founding facts.
2. **"不明" vs "（推定）" are different things.** If a fact comes from a real cited source but is inferential (e.g., "listed as a signatory on a change.org petition, structure inferred from name"), label it "（推定）" and note the basis in the news/caveats column or a footnote. If there is truly no signal, write "不明". Never leave a cell blank, and never silently guess without the "（推定）" tag.
3. **Deduplicate before writing rows.** Before researching, scan the input list for: (a) same org under legal-name vs common-name variants (e.g., "アジア女性資料センター" vs "NPO法人アジア女性資料センター"), (b) headquarters vs. regional branch (treat as separate rows only if the user's instructions say to, otherwise ask or default to merging with a note). State your merge decisions explicitly before the table.
4. **Timestamp volatile fields.** Any Instagram/X follower count must include the retrieval date, e.g. "9,304人（2026年8月時点）".
5. **Split large batches.** For >15 organizations, research well-documented national orgs and obscure local/regional orgs as separate passes — local orgs need different search strategies (see below) and get shortchanged if rushed alongside easy ones.
6. **For obscure local/regional groups**, don't rely on Wikipedia/national news alone. Check (in order): local newspaper archives (地方紙), prefectural/city 男女共同参画センター registered-group directories, NWEC (国立女性教育会館) group database, WAN (wan.or.jp) 団体データベース, change.org / 賛同団体 lists tied to relevant campaigns, and the org's own social accounts.
7. **Scale search effort to batch size.** Budget roughly 2-4 targeted web searches per organization for well-known national orgs, more for ambiguous/local ones. For batches of 15+, prefer launching an extended/background research task rather than doing it all inline — see `references/workflow.md`.

## Output schema (fixed order, all 17 columns, never blank)

See `references/schema.md` for the full column-by-column specification (definitions, allowed values for 領域, and worked examples). Load it before writing the table.

## Workflow

See `references/workflow.md` for the step-by-step process: intake → dedup pass → source-tiered research → table assembly → caveats section → (optional) save to Google Drive / Docs.

## Output format

Always end with:
- The Markdown table (all rows, one pass, in the fixed 17-column order).
- A short **Caveats** section listing: which rows are largely "（推定）", any unresolved identity ambiguities (e.g., a name that could refer to multiple entities), and volatile-data retrieval dates.

Do not omit the caveats section — it is part of the deliverable, not optional commentary.
