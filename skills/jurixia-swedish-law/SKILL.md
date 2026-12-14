---
name: jurixia-swedish-law
description: Research Swedish statutes (SFS), historical and upcoming amendments, preparatory works (förarbeten/propositions), Swedish court rulings, EU directives/case law, and validate statutory citations using the Jurixia MCP server. Use whenever a task involves Swedish law, EU legal compliance, or verifying legal citations.
---

# Jurixia Swedish & EU Law Research

Use the `jurixia` MCP server (`https://jurixia.com/mcp`) to ground all Swedish and EU legal analysis in exact, dated primary sources rather than memory.

## Core Principles

1. **Always verify exact statutory wording:** Never paraphrase Swedish statutes from memory when `get_paragraphs` or `search_law` is available.
2. **Preserve citation links:** Every legal citation returned by Jurixia includes a direct link to the exact section. Keep these links in your final answer so users can inspect the primary source.
3. **Check dates and pending changes:** When analyzing an older memo or contract, verify whether the law was in force on that date (`laws_in_force` / `get_paragraphs`) and check for amendments (`list_amendments`, `validate_citations`).

## Tool Selection Workflow

### 1. Swedish Statutes & Amendments
- `search_law`: Find Swedish statutes (SFS) by keyword or topic.
- `get_law`: Inspect a statute's structure, status, chapters, upcoming amendments, and related ordinances.
- `get_paragraphs`: Retrieve exact section-by-section wording (current or historical date) with direct section links.
- `list_amendments`: List all amendments to a law, affected sections, effective dates, and underlying propositions.
- `laws_in_force`: Check which statutes were in force on a specific date.
- `get_proposition`: Read preparatory works (*förarbeten* / government propositions) to clarify legislative intent.

### 2. Swedish Case Law
- `find_rulings`: Find court rulings citing a specific law or section (newest first).
- `search_rulings`: Search rulings by legal question, citation (e.g. `NJA 2018 s. 994`), or court.
- `get_ruling`: Retrieve the full ruling text and court metadata.

### 3. EU Law & Case Law
- `eu_directives`: Find EU directives implemented by a Swedish statute.
- `search_eu`: Search EU acts, rulings, and articles.
- `get_eu_act`: Read an EU regulation, directive, or decision in English.
- `get_eu_case`: Read an EU court judgment, opinion, or order point by point in English.

### 4. Citation Auditing & Watchlists
- `validate_citations`: Check whether statutory citations in an existing memo or contract are still current or have pending amendments.
- `list_watches`, `watch`, `unwatch`: View or manage legal watchlists for monitored statutes.
- `connection_status`: Diagnose account, subscription, or OAuth connection issues.

## Handling Authentication or Plan Errors

If a tool returns an error such as `no_plan`, `connection_expired`, `token_revoked`, `account_inactive`, or `missing_token`:
- Inform the user clearly that Jurixia requires an active subscription (`https://jurixia.com/subscription`) and a valid OAuth or Bearer connection (`https://jurixia.com/ai`).
- Note that OAuth approvals remain valid for 30 days from authorization; non-expiring Bearer keys for clients without OAuth can be generated at `https://jurixia.com/anslut`.
