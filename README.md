# WhatsApp Support Agent

> An AI agent on the official WhatsApp Cloud API that answers customer FAQs for small Indian businesses and hands complex chats to a human.

**Status:** 🚧 Building in public (started Dec 2026). This README is the design. Code is added as each roadmap item works.

---

## The problem

In India, customers message businesses on WhatsApp, not email. Small teams can't reply instantly, especially after hours, and most questions are the same: price, timings, location, availability, order status.

## My approach

- **Official WhatsApp Cloud API only** (no unofficial libraries that risk number bans).
- **Answers from a business knowledge base** (FAQ sheet + documents). If confidence is low, it doesn't guess.
- **Human handoff.** Customer types "agent" / "human", or the bot is unsure → the chat is flagged and the owner is notified. The bot stays quiet until the human closes the chat.
- **Order-status lookup.** Customers can send an order number and get the status from a Google Sheet or the shop's system.
- **Follows WhatsApp's rules.** Free-form replies only inside the 24-hour customer service window; outside it, only approved template messages.

## How it will work

```mermaid
flowchart LR
    C[Customer] --> WA[WhatsApp Cloud API]
    WA -->|webhook| API[FastAPI]
    API --> H{Human<br/>handling?}
    H -->|yes| N[Notify owner, stay silent]
    H -->|no| LLM[LLM + knowledge base]
    LLM --> CF{Confident?}
    CF -->|yes| WA
    CF -->|no| N
```

## Key design decisions

| Decision | Why | Trade-off |
|---|---|---|
| Official Cloud API | Reliable and compliant | Meta business verification + template approval |
| Verify webhook signature, dedupe message IDs | WhatsApp can resend webhooks; prevents double replies | — |
| Conversation state per phone number | Needed for handoff and context | Small database |
| Knowledge base in a Google Sheet | Business owners can edit FAQs without code | Sheet must be re-synced |

## Tech stack (planned)

Python 3.11 · FastAPI · WhatsApp Cloud API · OpenAI/Claude API · SQLite/Postgres · Google Sheets API

## Roadmap

- [ ] Webhook verification + receiving messages
- [ ] Replies from FAQ knowledge base
- [ ] Human handoff + owner notification
- [ ] 24-hour window handling + template messages
- [ ] Order-status lookup
- [ ] Evaluated with [agent-eval-suite](https://github.com/NishantK11/agent-eval-suite)

## Author

Nishant — SEO / GEO & AI Search Strategist, building AI agents and automations.

## License

MIT — see [LICENSE](LICENSE).
