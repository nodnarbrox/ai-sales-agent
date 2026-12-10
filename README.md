# AI Sales Agent ("Rick") — Claude closer for e-commerce

A case study of a Claude-powered sales assistant built for a Shopify storefront and Facebook Messenger.

> **The problem it solves:** generic store chatbots answer FAQs. This one *sells* — it reads the shopper's live cart, recommends real in-stock products, and closes — with a server-side check for proposed prices and specifications.

## What it does
- **Live cart awareness** — re-fetches the cart server-side on every turn, so the agent always reasons over the real basket, not client-supplied state.
- **Session memory** in Cloudflare KV — remembers the conversation across page loads.
- **Dynamic UI directives** — the model can render product cards, side-by-side compare, and buy-now buttons (14+ directive types), so chat drives the actual purchase.
- **Hallucination guard** — the server checks supported product claims against storefront data and blocks unsupported values on the guarded response path.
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
- The **guardrail architecture** — the model proposes product details and the server checks them against storefront data before rendering the guarded response.
- **Server-side cart retrieval** — trusting client state is the obvious bug; the server re-fetch closes it.
- **Multi-surface** — one agent, two front-ends (web + Messenger), shared session logic.

*This repository documents the implementation. Storefront behavior may change.*
