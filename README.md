# Ask Iggy for Gemini CLI

Connect **Ask Iggy** (powered by [MarketSizer](https://marketsizer.io)) to **Gemini CLI** — B2B market intelligence, company tech stacks, TriScore prospect briefs, buying/renewal signals, and pipeline insights directly in your terminal.

## Install

```bash
gemini extensions install https://github.com/marketsizer-gtm/ask-iggy-gemini-extension
```

## Sign In (OAuth 2.1 — No API Key Needed)

1. Start Gemini CLI (`gemini`).
2. Run `/mcp auth ask-iggy` to open the browser sign-in flow and choose your MarketSizer organisation.
3. Run `/mcp list` to confirm `ask-iggy` is connected.

## Example Prompts

- `Iggy, how many companies use HubSpot?`
- `Ask Iggy to find 10 accounts using Zendesk in Brazil`
- `Hey Iggy, summarize my open opportunities and who needs follow-up first`
- `Ask Iggy for a prospect brief on stripe.com`

## What's Included

- **Remote MCP Server (`gemini-extension.json`):** `https://mcp.marketsizer.io/mcp` (Streamable HTTP + OAuth 2.1 dynamic discovery)
- **Context Rules (`GEMINI.md`):** Fast routing for `"Ask Iggy"`, `"Hey Iggy"`, and `"Iggy …"` through zero-credit IggyQL (`query`) and `ask_iggy`

## Documentation & Support

- Setup guide & access requests: https://app.marketsizer.io/connect/ask-iggy
- Privacy policy: https://www.marketsizer.io/privacy-policy
