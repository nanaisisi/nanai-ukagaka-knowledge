# Vault Schema & Knowledge Compiler Protocol (`GEMINI.md`)

Welcome to **`nanai-ukagaka-knowledge`**, an **Open Knowledge Format (OKF v0.3)** knowledge base and curated resource catalog for the **Ukagaka (伺か)** ecosystem.

---

## 🏛 Architecture & Layering

1. **`raw/` (Immutable Source Snapshots)**:
   - Point-in-time survey logs, raw link inventories, and clipped reference notes (`raw/surveys/`).
   - **Never modify or delete** existing files under `raw/`; append new dated snapshots instead.
2. **`wiki/` (Compiled Knowledge Base)**:
   - `wiki/concepts/`: Taxonomy definitions, catalog metadata standards, and Ukagaka architectural layer models.
   - `wiki/sources/`: Domain-by-domain resource catalogs (`UKG-01` through `UKG-07`).
   - `wiki/entities/`: Key ecosystem organizations, hubs, and community projects.
   - `wiki/synthesis/`: Cross-cutting master resource table and implementation/verification reference maps (`UKG-08`).
3. **Navigation & Audit**:
   - `index.md`: Master index declaring `okf_version: "0.3"`.
   - `wiki/index.md`: Frontmatter-free OKF v0.3 §8 progressive-disclosure directory index.
   - `log.md`: Chronological audit log (no frontmatter, `## YYYY-MM-DD` newest-first per OKF v0.3 §9).

---

## 📐 OKF v0.3 Frontmatter Standard

Every note under `wiki/` (except `wiki/index.md`) must include valid OKF v0.3 YAML frontmatter:

```yaml
---
title: "Note Title"
type: concept | source-summary | entity | synthesis
description: "One-sentence summary of this note."
created: "YYYY-MM-DD"
updated: "YYYY-MM-DD"
tags:
  - ukagaka/domain
status: stable # draft | stable | deprecated
sources:
  - id: source-slug
    resource: "/raw/surveys/2026-12-28-initial-web-and-skill-survey.md"
generated:
  by: knowledge-compiler/gemini-neon
  at: "YYYY-MM-DDTHH:MM:SSZ"
aliases: []
---
```

> **Trust-Tier Integrity (OKF v0.3 §5.3)**: Omit `verified:` on agent-authored notes until explicit human review.

---

## 🏷️ Catalog Entry Metadata Standard

All catalog tables in `wiki/sources/` and `wiki/synthesis/master-resource-catalog.md` classify external resources using three controlled vocabularies (detailed in [Ukagaka Taxonomy & Catalog Schema](wiki/concepts/ukagaka-taxonomy-and-catalog-schema.md)):

- **`Authority`**: `primary`（公式仕様・開発元一次配布） / `secondary`（有志解説・Wiki・翻訳・まとめ） / `archive`（開発終了・歴史的参照・アーカイブ）
- **`Status`**: `active`（現行保守・稼働中） / `maintenance`（維持・更新緩やか） / `legacy`（開発終了・サイト残存） / `dead-archived`（本体消失・Wayback 等で参照） / `unverified`（未再検証）
- **`Archive`**: Wayback Machine 等の退避リンク、またはミラーリポジトリ（不要・未登録の場合は `-`）

---

## 🔗 Linking & Markdown Rules

- Use **OKF v0.3 relative Markdown links** (`[Label](../concepts/target.md)`) inside this repository. Never write local absolute paths.
- Use bundle-root paths starting with `/` for OKF frontmatter path fields (`sources[].resource`, `x-kc-*`, `superseded_by`).
- Never use `<br>` or other inline HTML tags inside Markdown tables.
- Maintain reciprocal links between related concepts, catalogs, entities, and syntheses.
