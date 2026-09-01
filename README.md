# AI Sales Agent ("Rick") — Claude closer for e-commerce

A Claude-powered sales agent embedded on a **live Shopify storefront** and **Facebook Messenger**. In production with real paying customers.

> **The problem it solves:** generic store chatbots answer FAQs. This one *sells* — it reads the shopper's live cart, recommends real in-stock products, and closes — without ever inventing a price or spec.

## What it does
- **Live cart awareness** — re-fetches the cart server-side on every turn (tamper-proof), so the agent always reasons over the real basket, not client-supplied state.
- **Session memory** in Cloudflare KV — remembers the conversation across page loads.
- **Dynamic UI directives** — the model can render product cards, side-by-side compare, and buy-now buttons (14+ directive types), so chat drives the actual purchase.
- **Hallucination guard** — every price/spec the model emits is verified against real inventory before it reaches the customer. If it can't be verified, it's blocked. This is the piece that makes an LLM safe to put in front of a buyer.
- **Facebook Messenger** — same agent auto-replies to DMs via the Graph API (verified live reply ~15s).

## Architecture
```
Shopify storefront  ─┐
Facebook Messenger  ─┼─▶ Cloudflare Pages Function ─▶ OpenRouter (Claude)
                     │         │
                     │         ├─ live cart re-fetch (Shopify API)
                     │         ├─ session memory (Cloudflare KV)
                     │         └─ hallucination guard (deterministic price/spec check)
                     └─▶ React chat widget
```

## Stack
Cloudflare Pages Functions · OpenRouter (Claude) · Cloudflare KV · Shopify API · Facebook Graph API · React (TypeScript)

## Why it's interesting technically
- The **guardrail architecture** — the model proposes, a deterministic checker disposes. No figure reaches the customer unverified. Directly applicable anywhere an LLM touches money.
- **Tamper-proof cart** — trusting client state is the obvious bug; the server re-fetch closes it.
- **Multi-surface** — one agent, two front-ends (web + Messenger), shared session logic.

*Live: luxuriouscomputers.com — open the chat.*
