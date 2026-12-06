# Private AI chats: deep-dive comparison of 17 products

[Back to wiki home](../README.md)

PureSquare product-team research, **as of 3 December 2026**. Extracted into this wiki from [Private AI competitors: a deep-dive comparison of 17 private AI chats](sources/Private-AI-competitors-deep-dive-2026-12-03.pdf).

Compares **Venice, Proton Lumo, Duck.ai, Confer, Maple, notrack.ai, NanoGPT, Kagi Assistant, Privatemode, Tinfoil, OpenGradient (DreamFort), NEAR AI, Ask Safely, Bearly, Secret Chat, xPrivo and FreedomGPT**: who can read chats, what each offers and charges, how each describes itself, and what a new entrant should learn.

| Companion page | What it holds |
|---|---|
| [Privacy matrix](private-ai-chats-privacy.md) | Who runs it, who can read prompts, models/TEE/verification, storage/training/sign-up/third parties/incidents |
| [Feature matrix](private-ai-chats-features.md) | 90 features across 7 groups, coverage counts, rare features, market gaps |
| [Offerings and pricing](private-ai-chats-pricing.md) | Free tiers, paid plans, API prices, bundles |
| [Competitor profiles](private-ai-chats-profiles.md) | Full write-up for each of the 17 |
| [Source PDF](sources/Private-AI-competitors-deep-dive-2026-12-03.pdf) | Original 46-page report |

Related earlier wiki work: [clean private assistants](clean-private-assistants.md) (ExpressAI / Lumo / Duck.ai / Brave Leo), [Venice teardown](venice-ai-teardown.md), [Proton Lumo teardown](proton-lumo-teardown.md). **ExpressAI and Brave Leo are not in this 17-product set**; keep those pages for the VPN-suite and browser-distribution angles.

**How this brief frames our product.** The PDF describes PureSquare Private AI as chat, apps and messaging experiences (WhatsApp / iMessage-style) on mostly open-weight models, processed inside a TEE with attestation, launching first in the **United States and Canada**, company registered in the **British Virgin Islands**. That framing is the deep-dive's planning context. It is **not** a rewrite of [page 1](../01-product-overview.md) or [page 8](../08-researcher-brief.md); where they conflict, treat those pages as product decisions and this deep dive as competitive research.

---

## Key terms

| Term | Plain meaning |
|---|---|
| **Inference** | The step where the model reads the prompt and produces a reply — when text is most exposed. |
| **Open-weight model** | Published weights anyone can run (Llama, Qwen, GLM, DeepSeek, gpt-oss). Frontier models (GPT, Claude, Gemini) are only run by their makers. |
| **Encryption in transit / at rest** | Scrambled on the wire or on disk; the company's servers can still read it in the middle. |
| **E2EE** | Encrypted on the device; only the intended endpoint can decrypt (your devices for history, or a verified sealed server for the AI step). |
| **TEE / confidential computing** | Hardware-isolated server memory the operator cannot read (AWS Nitro, Intel TDX, AMD SEV-SNP, NVIDIA confidential GPUs). |
| **Attestation** | Hardware-signed proof of exactly which software is running inside a TEE. An app can check it before sending text. |
| **Transparency log / Sigstore / reproducible builds** | Public records and build methods that let outsiders confirm the running software matches published code. |
| **Zero-logs / no-training / zero data retention** | Promises unless something makes them checkable. |
| **Zero-access encryption** | Stored data encrypted with a key the company does not hold. |
| **OHTTP relay** | A separate party forwards encrypted requests so the content reader never learns the IP, and the relay never learns the content. |
| **Aggregator / relay** | Forwards prompts to other companies' models; privacy depends on what is stripped and what the model company does. |
| **Evidence labels** | **Verified** (primary docs/code/certs/reporting) · **Claimed** (company statement only) · **Mixed** · **Not stated** · **Not checked** |

---

## 1. Summary: five groups

1. **Verifiable sealed-hardware specialists:** Confer, Tinfoil, Maple, Privatemode, NEAR AI. Strongest technically; small; mostly open-weight; expensive or developer/business oriented; Maple's trust chain runs through its own environment.
2. **Hybrid aggregators with an optional sealed-hardware lane:** Venice, NanoGPT. Almost every model + crypto; verifiable mode covers only part of the product.
3. **Anonymizing relays to frontier models:** Duck.ai, Kagi Assistant, DreamFort (OpenGradient), Secret Chat, Bearly, Ask Safely. Hide *who* is asking; the model company still reads *what* is asked.
4. **Privacy brands on their own servers without proof:** Proton Lumo, notrack.ai, xPrivo. Reputation and policy.
5. **Privacy language without a matching privacy policy:** FreedomGPT.

### Where a sealed-hardware-first product would stand out

No competitor combines **verifiable sealed-hardware processing**, **native apps on every major platform**, a **mass-market brand** and a **VPN bundle**. Verifiable products are small; big brands (Duck.ai, Lumo, Venice) can still read prompts. A new entrant would **not** stand out on encrypted history, free tier, web search, uploads (already common), or raw model choice (relays offer frontier models a sealed-only product cannot).

### Who can read chats — one-line table

| Product | Group | Who can read your chats | Can you verify it? | Honest one-line verdict |
|---|---|---|---|---|
| **Confer** | Verifiable TEE | Nobody at Confer in principle; decrypt only inside sealed env; history keyed from passkey | Yes — app checks hardware proof; reproducible builds; public log. No independent audit found | Strongest E2E design (Signal creator). $34.99/mo; web + iPhone; unnamed open models only |
| **Tinfoil** | Verifiable TEE + infra | Nobody at Tinfoil in principle; open models in sealed HW; keeps security/ops logs ≤90 days incl. IP | Yes — kits check proof, build record, key every connection; open source | Best-documented verifiable stack; quietly powers Duck.ai / NanoGPT / Maple sealed lanes; own chat small (web+iOS, $20) |
| **Maple** | Verifiable TEE | Nobody at Maple in principle; encrypt to Maple Nitro, then sealed GPU partners (e.g. Tinfoil) | Partly — app verifies Maple; Maple verifies GPU. Unconfirmed review alleges key-handling weaknesses | Polished apps everywhere; Bitcoin; no-email accounts; trust chain through Maple's AWS + single signing key |
| **Privatemode** | Verifiable TEE, B2B | Nobody at Edgeless/hosts with SDK or local proxy; hosted web also trusts Edgeless + Cloudflare | Yes with SDK/proxy; public source; reproducible; ISO 27001 + BSI C5 | Most certified; EU-only processing; for regulated business/devs |
| **NEAR AI** | Verifiable infra | Nobody for 16/65 sealed models; model companies for other 49 | Yes for sealed 16; no for rest | Strong design; consumer chat deprecated; Nov 2026 breach |
| **Venice** | Hybrid + optional TEE | Default Private: Venice/partners can read (contractual ZDR). Anonymous: frontier may store. Pro TEE/E2EE text: sealed env only | Only for Pro TEE/E2EE text; Nov 2026 review disputed part of E2EE; default is promise | Best-known privacy chat; Nov 2026 labels overstated infra; withdrew "self-hosted" claim |
| **NanoGPT** | Hybrid + optional TEE | Standard: NanoGPT + provider. Private Mode (text): nobody at NanoGPT (Tinfoil) | Yes in Private Mode (receipt); no on standard | Candid docs; crypto; no account; strongest only in Private Mode text |
| **Duck.ai** | Anonymizing relay | Model company reads prompt (no IP/account). DDG servers also see plaintext. Two open models in Tinfoil, but DDG sees text first | No — contracts/policy only | Free, large brand, frontier models, VPN-bundled. Anonymous, not confidential |
| **Kagi Assistant** | Anonymizing relay | Kagi + model company; threads tied to Kagi account | No | Best model selection for Kagi payers; providers may keep ≤30 days |
| **DreamFort** | Relay + verifiable gateway | Model company reads content; relay sees IP not content; gateway sees content not IP | Partly — gateway in TEE, OSS; model co outside proof | Real design for frontier + media; homepage overstates; privacy page accurate |
| **Bearly** | Multi-model + privacy settings | Model company reads prompts; Bearly claims no name/account/IP, no copy. Optional E2EE for *stored* chats | No for AI step | Broad features + desktop; privacy is a setting |
| **Secret Chat** | Anonymizing relay | Model company + Secret Chat servers in transit; delete ≤24h claimed | No | Small Montenegro aggregator; strips identity, forwards prompts |
| **Ask Safely** | Policy / scam focus | Anthropic + Ask Safely; auto-delete timer | No — SOC 2 claimed, report not seen | Pivoted to scam checking; "privacy" = auto-delete while Anthropic processes |
| **Proton Lumo** | Brand, no proof | Proton decrypts to run model; saved history zero-access | No — apps OSS only; no audit; TEE promised later | Most trusted brand; CEO: not E2EE; "fully open source" is apps only |
| **notrack.ai** | Brand, no proof | Operator can read; policy keeps chats/IP/country/browser 30 days | No | Homepage "keeps nothing" vs policy; Florida operator |
| **xPrivo** | Brand, EU hosts | Operator + EU hosts; Pro may hit external models (US law) | No — client OSS, no audit | No account, EU hosting; free has ads; trust-based |
| **FreedomGPT** | Privacy language | FreedomGPT + chosen provider; policy: no expectation of privacy. Offline desktop = on-device | N/A for cloud; offline inspectable | Markets private; policy says opposite. Only offline is genuinely private |

---

## 6. Messaging and positioning

Five positioning styles:

1. **Verifiable privacy** ("we cannot see it, and you can check"): Confer, Tinfoil, Maple, Privatemode, NEAR AI.
2. **Privacy branding** ("we do not log / train"): Lumo, notrack.ai, xPrivo, Kagi, Ask Safely.
3. **Anonymity** ("they will not know it is you"): Duck.ai, Secret Chat, DreamFort, Bearly.
4. **Crypto and uncensored** ("private, unrestricted"): Venice, NanoGPT, DreamFort, notrack.ai.
5. **Local** ("never leaves your device"): only FreedomGPT offline — undercut by a cloud product that disclaims privacy.

Claims fail where wording outruns architecture (Venice "self-hosted", Lumo "fully open source", notrack "keeps nothing", DreamFort "no single party…"), or where software around a real enclave fails (NEAR AI breach). Products that publish limits (Tinfoil, NanoGPT, Maple's "what the check does not prove", DreamFort privacy page) hold up best.

Headline claim vs reality for each product is in [profiles](private-ai-chats-profiles.md#messaging-claims-vs-reality).

---

## 7. Best suited for

| User type | Best fits | Why | Avoid |
|---|---|---|---|
| Casual privacy-conscious | Duck.ai, Proton Lumo, Maple | Free/cheap, no account or trusted brand, good apps | notrack.ai, FreedomGPT |
| Journalists / activists / at-risk | Confer, Maple (anonymous), Tinfoil | Operator cannot read; checkable; little stored | Promise-only including Lumo and Venice default |
| Developers / API | Tinfoil, Privatemode, NEAR AI (sealed), NanoGPT Private Mode | Verifying SDKs, OpenAI-compatible APIs, published code | NEAR AI Incognito models for sensitive work |
| Enterprise / regulated | Privatemode (EU), Tinfoil, Maple Team, Bearly Enterprise | Certs, DPAs, SSO, EU processing | Consumer-only, no DPA |
| Crypto users | Venice, NanoGPT, Maple, DreamFort, Secret Chat | Wallet / Bitcoin / Nano / USDC / no email | Kagi, Lumo (account-tied) |
| Apple / Proton / Kagi ecosystems | Confer+Maple on iPhone; Lumo; Kagi Assistant | Fit existing accounts | — |
| Creators wanting uncensored media | Venice, DreamFort, NanoGPT, Secret Chat | Media breadth, light filtering | Expecting verifiable privacy for media |
| Less technical, scam-worried | Ask Safely | Scam checks + auto-delete | Expecting protection from the model provider |

---

## 8. Recommendations for a new entrant

Written for a private AI chat entrant such as Private AI:

1. **Occupy the gap.** Verifiable TEE chat + native iOS/Android/desktop + mass-market brand + VPN bundle does not exist. Confer is iPhone/web at $34.99; Tinfoil has no Android; Maple's trust chain is its own AWS; Duck.ai / Lumo / Venice can still read prompts.
2. **Encrypt from the device into the sealed environment**, not merely inside it. Duck.ai and NanoGPT's standard sealed routes show enclaves prove little if the operator's servers read the prompt first. Copy Confer / Tinfoil / NanoGPT Private Mode.
3. **Encrypted history from launch**, keys held by the user. If the company holds keys, say so.
4. **Avoid broken claim patterns:** "keeps nothing" while keeping logs; "fully open source" for apps only; "self-hosted" when partners host; "E2EE" without client verification; "no single party can see it" when a model maker reads content; "private" beside a policy that disclaims privacy.
5. **Meet the baseline at launch:** ~10–20 free messages/day; web search as a labelled exit from the private path; file/photo upload; projects/folders; visible deletable memory; no-training promise; iOS + Android + web; use without email (account-number or similar). Crypto or no-email sign-in is expected by a VPN audience.
6. **Copy what works:** Tinfoil's per-connection check and one-bit safety flag; Maple's "check the enclave" page and "what the check does not prove"; Privatemode's metadata retention trust page; NanoGPT receipts; Bearly per-model retention badges.
7. **Expect shared infra; scrutinise enclave software.** Tinfoil is becoming the common sealed backbone for Duck.ai, NanoGPT and Maple — strong supplier, weak differentiator. NEAR AI breach: inference software inside the enclave needs the same scrutiny as the enclave.
8. **Frontier models as a separate labelled lane.** Keep them out of any "verified private" claim; name the maker and state they can read content.

---

## 9. Not verified and open items

Hands-on testing was **not** done. Highlights:

- No product signed up / paid / tested; free limits from vendor pages and reviews.
- No attestation verifier was run (Tinfoil CLI, NanoGPT receipts, NEAR AI verifier, Maple proof page).
- Confer site is JS-only; plans from App Store / TechCrunch / third-party (incl. competitor Morse).
- xPrivo site returned HTTP 403; Pro price not verified.
- zoan.space Maple/Venice reviews are AI-assisted individual allegations — unconfirmed.
- Ask Safely / Tinfoil SOC 2: no report seen.
- Tinfoil free: chat page says 3 msgs/day; some third parties say no free tier.
- Venice independent researcher claims (model identity, cache leakage) not reproduced.
- Feature cells from docs/changelogs/stores/code/pricing — not product use. "Not stated" common for thin docs.
- Several late-2026 ChatGPT/Claude/Gemini/Grok market features from secondary roundups.

Full list: PDF §9. Source list: PDF Sources (115+ URLs) and the [source PDF](sources/Private-AI-competitors-deep-dive-2026-12-03.pdf).
