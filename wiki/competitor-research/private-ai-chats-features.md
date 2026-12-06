# Private AI chats: feature comparison (17 products)

[Back to deep-dive hub](private-ai-chats-deep-dive.md) · [Wiki home](../README.md)

Source: PureSquare deep dive, **3 December 2026** ([PDF](sources/Private-AI-competitors-deep-dive-2026-12-03.pdf)). Built bottom-up into a master list of **90 features in 7 groups**, plus **12 market features** that ChatGPT / Claude / Gemini / Perplexity / Grok had in late 2026 that **none of the 17** offer.

Cell legend in the source PDF: Yes / Partial / No / Not stated; evidence letters `[D]` docs, `[C]` changelog, `[A]` app store, `[P]` pricing, `[G]` GitHub, `[B]` blog, `[R]` review/press/search summary. Per-product grid cells for all 90×17 combinations are in the PDF (pp. 16–25); this page keeps the **coverage counts**, **baseline / rare / gaps**, and **who fully offers** each feature.

---

## Method (short)

Inventories from each product's docs, help, API docs, changelogs, blogs, App Store / Play listings, GitHub, pricing; third-party only when own pages could not be read. Merged into one master list so every row is something at least one product has. Snapshot **3 December 2026**.

---

## Baseline: ten features most already have

A new entrant should treat these as table stakes (full offer count / 17):

1. File and PDF upload — **16**
2. Web app — **16**
3. Custom instructions / assistants / personas — **15**
4. Web search with sources — **15**
5. Image / photo understanding — **14**
6. Free tier — **14**
7. Voice input (dictation) — **14**
8. Open-weight models — **12**
9. iPhone app — **12**
10. Model picker switchable mid-chat — **11**

---

## Rarest features (clearest differentiators)

1. App checks hardware proof before sending, **every** chat and model — only **Confer, Tinfoil** (six others partial).
2. Import past chats from ChatGPT or Claude — only **Tinfoil**.
3. Warn / redact personal data before send — **Tinfoil, NanoGPT, Secret Chat**.
4. Test own model providers with decoy prompts — only **NanoGPT**.
5. Hide user IP from the service itself via OHTTP — only **DreamFort** (five others hide IP only from the model provider).
6. Independent security certification — only **Privatemode** (ISO 27001 + BSI C5). Tinfoil and Ask Safely claim SOC 2 without published report.
7. Browser agent / computer use — only **Bearly** fully; Maple Work = desktop agent for files/apps.
8. Scheduled / recurring tasks — only **Bearly** (Routines).
9. Downloadable offline on-device model — only **FreedomGPT**.
10. Scam checking of texts, emails, links, numbers — only **Ask Safely**.

---

## Gaps worth building (named in the deep dive)

1. **Assistant inside WhatsApp / iMessage / Telegram** — none native. Venice documents self-hosted NanoClaw; NEAR AI IronClaw on Telegram/Slack (technical). Leading assistants moving here (Grok Bot in Slack/Teams).
2. **Agents that work inside sealed hardware** — Confer confidential workers (Sep 2026: PDFs, spreadsheets); Tinfoil Bunkers (19 Nov 2026); Maple Work (updated 27 Nov 2026). Gemini Tasks runs errands in hardware-isolated machines.
3. **Private memory + searchable history** — only 6 have cross-chat memory; **Confer** alone has E2EE memory the operator cannot read. Tinfoil: encrypted semantic search, cross-chat memory "coming". Duck.ai: on-device past-chat search.
4. **Scheduled / proactive tasks** — only Bearly schedules; ChatGPT / Gemini / Grok already schedule or offer unprompted work.
5. **Private live voice** — five offer two-way voice, all send audio to a model provider (Duck.ai → OpenAI via relay). No sealed-hardware product offers live voice; ChatGPT already does live video + screen share in voice.

---

## Coverage by feature

### Privacy and security

| Feature | Full | Partial | Products that fully offer it |
|---|---:|---:|---|
| Hardware proof checked by app before sending | 2 | 6 | Confer, Tinfoil |
| Open-source client or verifier | 6 | 5 | Confer, Tinfoil, Maple, Privatemode, NEAR AI, DreamFort |
| Reproducible builds + public transparency log | 3 | 1 | Confer, Tinfoil, Privatemode |
| Chat history unreadable to operator | 8 | 4 | Confer, Tinfoil, Privatemode, NanoGPT, Duck.ai, Secret Chat, Proton Lumo, xPrivo |
| E2EE sync across devices | 6 | 3 | Confer, Tinfoil, Maple, NanoGPT, Duck.ai, Proton Lumo |
| Private-only or ZDR model setting | 8 | 5 | Confer, Tinfoil, Maple, Privatemode, Venice, Bearly, Proton Lumo, xPrivo |
| Temporary / incognito chats | 5 | 2 | Tinfoil, Kagi Assistant, Proton Lumo, notrack.ai, FreedomGPT |
| Automatic deletion timer | 2 | 3 | Kagi Assistant, Ask Safely |
| Export chats | 3 | 2 | Tinfoil, Kagi Assistant, Secret Chat |
| Import chats from ChatGPT/Claude | 1 | 1 | Tinfoil |
| Delete all chats in one step | 3 | 1 | Tinfoil, Maple, Duck.ai |
| IP hidden from the service itself | 1 | 5 | DreamFort |
| Use without email | 10 | 3 | Most; see PDF grids |
| Crypto payments | 6 | 0 | Maple, Venice, NanoGPT, Kagi Assistant, DreamFort, Secret Chat |
| Published sub-processors / providers list | 6 | 3 | Tinfoil, NanoGPT, Duck.ai, Kagi Assistant, Secret Chat, Ask Safely |
| Independent audit / certification | 1 | 3 | Privatemode |
| Personal-data warning / redaction before send | 3 | 0 | Tinfoil, NanoGPT, Secret Chat |
| Per-answer privacy receipt / report | 2 | 4 | NanoGPT, Secret Chat |
| Tests own providers for misuse | 1 | 0 | NanoGPT |

### Models

| Feature | Full | Partial | Fully offer |
|---|---:|---:|---|
| Open-weight models | 12 | 4 | Most |
| Frontier models (GPT/Claude/Gemini/Grok) | 8 | 3 | Venice, NanoGPT, Duck.ai, Kagi, DreamFort, Bearly, Secret Chat, FreedomGPT |
| Model picker mid-chat | 11 | 3 | Most |
| Automatic model routing | 4 | 1 | Tinfoil, Venice, Secret Chat, FreedomGPT |
| Reasoning / thinking controls | 9 | 1 | Most |
| Uncensored / abliterated models | 5 | 1 | Venice, DreamFort, Secret Chat, notrack.ai, FreedomGPT |
| Very long context (≥1M tokens) | 2 | 3 | Privatemode, Venice |
| Bring your own model / custom hosting | 2 | 0 | Tinfoil, NEAR AI |
| Bring your own provider key | 2 | 0 | NanoGPT, xPrivo |

### Chat and productivity

| Feature | Full | Partial | Fully offer |
|---|---:|---:|---|
| Web search with sources | 15 | 0 | Most |
| Deep research reports | 4 | 1 | Tinfoil, Kagi, Bearly, Ask Safely |
| File / PDF upload | 16 | 0 | Most |
| Image understanding | 14 | 2 | Most |
| Canvas / artifacts / widgets | 3 | 1 | Tinfoil, Venice, Bearly |
| Projects / folders + shared instructions/files | 8 | 3 | Confer, Tinfoil, Maple, NanoGPT, Kagi, Bearly, Secret Chat, Lumo |
| Custom assistants / personas / instructions | 15 | 1 | Most |
| Memory across chats | 6 | 0 | Confer, Venice, NanoGPT, Bearly, Ask Safely, Lumo |
| Search across past chats | 5 | 1 | Tinfoil, NanoGPT, Duck.ai, Kagi, Bearly |
| Scheduled / recurring tasks | 1 | 2 | Bearly |
| Share chat by link | 7 | 0 | Tinfoil, Venice, Duck.ai, Kagi, Bearly, Ask Safely, FreedomGPT |
| Branch / edit conversation | 2 | 1 | Kagi, Secret Chat |
| Several models answer at once | 4 | 1 | Bearly, Secret Chat, notrack.ai, FreedomGPT |
| Voice dictation | 14 | 1 | Most |
| Read answers aloud | 6 | 1 | Maple, Venice, NanoGPT, Bearly, Ask Safely, notrack.ai |
| Live two-way voice | 5 | 1 | Venice, Duck.ai, Bearly, Ask Safely, FreedomGPT |
| Meeting recording / transcripts | 2 | 0 | Venice, Bearly |
| Summarize / act on current web page | 2 | 2 | Duck.ai, Bearly |
| Scam checking | 1 | 0 | Ask Safely |

### Creation

| Feature | Full | Partial | Fully offer |
|---|---:|---:|---|
| Image generation | 8 | 2 | Venice, NanoGPT, Duck.ai, DreamFort, Bearly, Secret Chat, Lumo, FreedomGPT |
| Image editing by instruction | 7 | 1 | Venice, NanoGPT, Duck.ai, DreamFort, Secret Chat, Lumo, FreedomGPT |
| Video generation | 6 | 0 | Venice, NanoGPT, DreamFort, Bearly, Secret Chat, FreedomGPT |
| Video editing (extend/upscale/timeline) | 2 | 0 | Venice, DreamFort |
| Face swap into clips | 2 | 0 | Venice, DreamFort |
| Music / sound generation | 2 | 0 | Venice, NanoGPT |
| Voice cloning / changing | 2 | 0 | Venice, NanoGPT |
| Code execution sandbox | 3 | 2 | Confer, Maple, Bearly |
| Create docs / slides / spreadsheets | 3 | 0 | Confer, Bearly, Secret Chat |
| Analyze spreadsheet data | 3 | 1 | Confer, Kagi, Bearly |
| Characters / roleplay | 3 | 2 | Venice, NanoGPT, FreedomGPT |
| Public gallery / social feed | 2 | 0 | Venice, DreamFort |
| Watermark / AI-content detection | 2 | 0 | Privatemode, NanoGPT |

### Agents and integrations

| Feature | Full | Partial | Fully offer |
|---|---:|---:|---|
| Agent on computer / files | 2 | 3 | Maple, Bearly |
| Browser agent | 1 | 0 | Bearly |
| MCP support | 4 | 1 | Maple, Venice, NanoGPT, Bearly |
| Connectors (email/calendar/drive) | 3 | 3 | Confer, Maple, Bearly |
| Public API | 8 | 2 | Tinfoil, Maple, Privatemode, NEAR AI, Venice, NanoGPT, Bearly, notrack.ai |
| OpenAI-compatible API | 6 | 0 | Tinfoil, Maple, Privatemode, NEAR AI, Venice, NanoGPT |
| Multi-language SDKs | 5 | 2 | Tinfoil, Privatemode, NEAR AI, NanoGPT, DreamFort |
| CLI | 5 | 1 | Tinfoil, Maple, Privatemode, Venice, NanoGPT |
| Coding-agent integrations (Claude Code, Codex, Cursor) | 7 | 1 | Tinfoil, Maple, Privatemode, NEAR AI, Venice, NanoGPT, Bearly |
| Browser extension | 3 | 2 | NanoGPT, Bearly, Secret Chat |
| Messaging apps (WhatsApp/iMessage/Telegram/Slack) | 0 | 3 | **None** fully |
| Phone assistant / home-screen widget | 2 | 1 | Venice, Proton Lumo |
| AI-agent payments (x402 / Lightning) | 3 | 0 | Venice, NanoGPT, DreamFort |

### Platforms

| Feature | Full | Partial | Fully offer |
|---|---:|---:|---|
| Web app | 16 | 0 | Most |
| iPhone app | 12 | 0 | Most |
| Android app | 9 | 0 | Most |
| Mac app | 6 | 4 | Maple, NEAR AI, Duck.ai, Bearly, Lumo, FreedomGPT |
| Windows app | 5 | 1 | Maple, Duck.ai, Bearly, Lumo, FreedomGPT |
| Linux app | 3 | 1 | Maple, Bearly, Lumo |
| Offline / on-device model | 1 | 2 | FreedomGPT |
| Self-hosting | 3 | 4 | Privatemode, xPrivo, FreedomGPT |

### Teams and billing

| Feature | Full | Partial | Fully offer |
|---|---:|---:|---|
| Free tier | 14 | 2 | Most |
| Team plans + admin | 6 | 1 | Tinfoil, Maple, Privatemode, NanoGPT, Bearly, Lumo |
| SSO + provisioning | 2 | 0 | Privatemode, Bearly |
| Usage dashboard / spend controls | 7 | 2 | Maple, Privatemode, NEAR AI, NanoGPT, DreamFort, Bearly, Secret Chat |
| Pay-as-you-go without subscription | 7 | 2 | Tinfoil, Privatemode, NEAR AI, Venice, NanoGPT, DreamFort, Secret Chat |
| Bundled with other services | 3 | 0 | Duck.ai, Kagi Assistant, Proton Lumo |
| Ads in free product | 2 | 1 | notrack.ai, xPrivo |

---

## Market features nobody in the 17 has

| Gap | Who has it among leading assistants | Closest among the 17 |
|---|---|---|
| AI pays for purchases after approval | ChatGPT Wallet; Gemini Tasks with confirm | Venice / NanoGPT / DreamFort machine payments for **developers** only |
| Live video + screen share in voice | ChatGPT voice | None |
| Collaborative AI spreadsheets / whiteboards | Claude Sheets / Whiteboards (beta) | Confer / Bearly create files, no live collab |
| Docs that refresh from connected apps on a schedule | ChatGPT Space Pages | Bearly Routines |
| Multi-agent team splitting one task | Perplexity Multiagent (≤16) | Bearly Council / Secret Chat AI Council **compare** answers, don't split work |
| Skills learned automatically from how you work | Perplexity Brain | Lumo / Bearly skills user-written |
| Shared team assistants in Slack / Teams | Grok Bot 1.0 Team Bots | NEAR AI IronClaw on Slack/Telegram |
| Proactive unprompted offers to help | Grok Bot proactive teammates | None |
| Link bank / investment accounts | Claude Personal Finance (beta) | Maple Work → YNAB, Privacy.com |
| Task agent in isolated cloud VM for errands | Gemini Tasks (HW-isolated VM) | Confer workers / Tinfoil Bunkers run code in sealed machines, not web errands |

---

## Implication for our feature list

The deep dive's baseline + rare + gap lists are the closest thing in the wiki to an **exhaustive competitive feature inventory**. They are still **not** a finished Private AI PRD: our [page 1](../01-product-overview.md) / [page 8 §1.3](../08-researcher-brief.md) remain the product capability decisions. Use this page to decide what must ship at parity, what differentiates (device→TEE attestation, VPN bundle, messaging surfaces), and what to refuse (uncensored/abliterated lanes that conflict with [page 5](../05-content-policy-and-trust-safety.md)).
