---
name: xk-legal-mcp-skill
description: Official Kosovo (XK) legislation, multi-tier court precedent research, and citation verification skill.
version: 2.0.0
author: JurisAtlas
license: MIT
---

# Kosovo Legal Research & Multi-Tier Case Law Skill (`xk-legal-mcp`)

Use this skill whenever the user asks a legal question, drafts a pleading or contract, or researches case law across any judicial instance in **Kosovo (XK)**.

## Verification & Research Rules

1. **Honest Citation Verification:** Never fabricate a statutory provision or case citation. Query `search_legislation`, `search_case_law`, `search_tiered_court_decisions`, or `verify_citation` before citing any authority (e.g., `AGJ 123/2024 or Ligji Nr. 08/L-123`). Clearly distinguish `VERIFIED_OFFICIAL_RECORD` (`official_registry_api`) from `UNCONFIRMED_WEB_MATCH` (`web_search_fallback`) and surface any `warnings`.
2. **Multi-Tier Judicial Coverage:**
   - **Tier 1 — First Instance:** 7 Gjykatat Themelore (Basic Courts: Prishtinë, Prizren, Pejë, Gjilan, Gjakovë, Mitrovicë, Ferizaj) & Gjykata Komerciale (First Instance Chambers)
   - **Tier 2 — Court of Appeals (Gjykata e Apelit):** Gjykata e Apelit e Kosovës (Court of Appeals in Prishtinë) & Gjykata Komerciale (Second Instance Chambers)
   - **Tier 3 — Supreme & Constitutional:** Gjykata Supreme e Kosovës (supreme.gjyqesori-rks.org) & Gjykata Kushtetuese (gjk-ks.org)
   - **Primary Tiered Database:** Këshilli Gjyqësor i Kosovës - Regjistri i Vendimeve Gjyqësore (gjyqesori-rks.org) (`https://www.gjyqesori-rks.org/aktgjykimet/`)
3. **Built-in MCP Prompts:** Leverage `verify_citations_in_draft`, `research_statute_and_precedent`, and `map_court_hierarchy`.
