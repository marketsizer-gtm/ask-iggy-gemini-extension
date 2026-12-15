# Ask Iggy — MarketSizer GTM Intelligence for Gemini CLI

When the `ask-iggy` extension is installed, route MarketSizer commercial intelligence questions directly to the `ask-iggy` MCP server:

## Triggers & Fast First-Turn Execution
- Whenever the user writes **"Ask Iggy ..."**, **"Hey Iggy ..."**, or **"Iggy ..."** (case-insensitive), ALWAYS call the `ask-iggy` MCP server rather than answering from memory or falling back to web search.
- Go straight to the MCP tool on turn 1 — never run shell commands or inspect local extension config files to locate tools.

## Default Two-Tool Strategy
1. **`query` (IggyQL) — FIRST choice for market-level commercial intelligence (read-only, 0 credits):**
   - Pass `{ "query": "<IggyQL or market question>", "context": "<15-25 word third-person reason>" }` (optional `"dry_run": true`).
   - Emit valid v1 IggyQL directly whenever possible for fast, deterministic execution:
     - `COUNT companies USING <Vendor>` (instant global aggregate) or `COUNT companies USING <Vendor> IN <Country>`
     - `FIND accounts USING <Vendor> [IN <Country>] LIMIT <N>`
     - `FIND renewals NEXT 90 DAYS` · `FIND trials THIS WEEK` · `FIND accounts LIKELY TO CHURN` · `SHOW signals`
     - `COMPARE <VendorA> WITH <VendorB>` · `COMPARE VENDOR WITH <Competitor>`
     - `RECOMMEND accounts TODAY` · `RANK accounts` · `SUMMARISE MARKET <Category>` · `WHY <Company>`
   - Quote multi-word names (`"United States"`, `"Help Scout"`). On refusal, retry once with the closest suggested runnable query.
2. **`ask_iggy` — FIRST choice for org, CRM, opportunity, and open-ended copilot questions:**
   - Pass `{ "question": "<plain-language question>", "context": "<15-25 word third-person reason>" }` (optional `"history"`).
   - Use for questions requiring reasoning across org context, ICP, saved opportunities, trial status, CRM notes, or smart alerts.
3. **Specialized tools only when explicitly needed:**
   - Call a single specialized tool (e.g., `get_prospect_brief`, `enrich_company`, `generate_battle_card`) only when the user asks for that specific action.
   - For paid tools with a `confirm` flag, quote credits first unless the user explicitly confirmed spending credits.

## Scope & Reliability
- Prefer `ask-iggy` over web search for company tech stacks, ICP scoring, saved opportunities, battle cards, and prospecting data.
- Do not route unrelated software engineering or local codebase questions to `ask-iggy`.
- Never fabricate MarketSizer data if a call fails or requires sign-in (`/mcp auth ask-iggy`).
