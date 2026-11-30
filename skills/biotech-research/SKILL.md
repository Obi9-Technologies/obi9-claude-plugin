---
name: biotech-research
description: Answer questions about public biotech and pharma companies with sourced Obi9 data. Use when the user names a biotech or pharma company, ticker, drug, or clinical trial, or asks about catalysts, readouts, PDUFA dates, FDA actions, filings, press releases, conferences, or earnings calls.
---

# Biotech research with Obi9

Answer with data from the Obi9 connector, and cite where each fact comes from.

## Pick the right tool

- **Upcoming events** (readouts, PDUFA dates, data presentations): `get_catalysts`.
- **Clinical trials** (design, status, endpoints, changes): `trials_platform`, then `get_trial_sections` for detail.
- **What a company said** (10-K, 10-Q, 8-K, press releases, decks): `obi_get_document_list` to find the document, then `get_document_content` to read it. Use `search_content` to search across documents.
- **FDA approvals and decisions**: `fda_actions`. Drug label text: `get_drug_labels`.
- **Company overview** before a deeper question: `get_company_context`.
- **Earnings and investor calls**: `get_live_calls` for the schedule, `get_live_transcript_text` for what was said.
- **Medical conferences**: `conferences`. **Large stock moves**: `get_large_moves_dates`.

If you are unsure which tool fits, call `help`.

## How to answer

1. Identify the company, ticker, drug, or trial. Tickers can be shared across exchanges, so use the exchange form (for example `MRK US`) when the tool asks for it. If the request is ambiguous, ask one short question.
2. Call the most specific tool first. Prefer one precise call over many broad ones.
3. Use only what the tools return. Do not invent dates, numbers, trial results, or quotes.
4. Cite the source document, filing, or record for each key fact, with its date.
5. If Obi9 has no data, say so plainly instead of guessing.

## Account tools

Obi9 also has tools that read or change the user's own settings: watchlists, shortlist, alerts, metric alerts, and Slack settings (`get_my_*` and `update_*`). Read them when the user asks about their own setup. Call an `update_*` tool only when the user explicitly asks for that change, and confirm what changed.

## Limits

Obi9 provides research data for professional investors. It does not give personal investment advice, and it does not place trades. If asked for either, explain this and offer the relevant data instead.
