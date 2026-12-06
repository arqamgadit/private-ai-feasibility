# Private AI chats: privacy comparison (17 products)

[Back to deep-dive hub](private-ai-chats-deep-dive.md) · [Wiki home](../README.md)

Source: PureSquare deep dive, **3 December 2026** ([PDF](sources/Private-AI-competitors-deep-dive-2026-12-03.pdf)). Three tables: operators and who can read; models / TEE / verification; storage, training, sign-up, third parties, incidents.

---

## Who runs it, where it runs, who can read, encryption

| Product | Company / jurisdiction | Where processing happens | Who can read prompts / responses | Encryption |
|---|---|---|---|---|
| **Confer** | Confer (Moxie Marlinspike). HQ/jurisdiction not stated | Sealed confidential VMs Confer runs; GPU owner not named | Nobody including Confer (claimed); open-weight models Confer runs — no outside model co | E2EE device → sealed env. History/memory/folders/attachments keyed from passkey |
| **Tinfoil** | Tinfoil, Inc., California (SF reported, not independently confirmed) | Confidential CPUs/GPUs Tinfoil operates; DC owner not named | Nobody at Tinfoil by design; open-weight. Web search from enclave to Exa / context.dev under ZDR. Safety check: one-bit flag + conversation ID to Tinfoil | Encrypted client → sealed env; chat backups encrypted |
| **Maple** | OpenSecret / Maple Privacy Labs, Austin TX (not re-checked) | Maple AWS Nitro Enclave → sealed GPUs at Tinfoil, Continuum. Maple owns no GPUs | Maple claims nobody at Maple/Amazon/GPU hosts. Unconfirmed review: Amazon KMS policy could let admin decrypt keys | E2EE device → Maple sealed env; chats stored encrypted |
| **Privatemode** | Edgeless Systems GmbH, Bochum, DE / EU law | Scaleway (FR) + Lyceum (DE); EU only | With SDK/local proxy: nobody at Edgeless/hosts. Hosted web: also Edgeless + Cloudflare. Proxyless API: no client-side check | Client → AI worker; some headers visible as metadata |
| **NEAR AI** | Jasnah Inc. dba NEAR AI. HQ not stated | Own Intel TDX + NVIDIA confidential GPUs for 12 models; attested third-party for 4; 49 routed to model cos | Sealed 16: nobody at NEAR AI. Other 49 (Incognito): model company | Sealed: client-held keys. Incognito: content reaches model co |
| **Venice** | Venice.ai (Erik Voorhees), Wyoming USA (not re-checked) | Own + partner GPUs. Nov 2026: Baseten, DeepInfra, SpaceXAI; researcher traced 14/18 image models to Baseten/DeepInfra/Fireworks/Parasail. TEE via NEAR AI Cloud + Phala | Default Private: Venice/partner can read (contractual no-keep/no-train). Anonymous: frontier may store. Pro TEE/E2EE text: sealed env only | Not E2EE by default. True E2EE Pro text only; disables search/memory. Nov 2026 review disputed Phala decryption path (low evidence) |
| **NanoGPT** | NanoGPT LLC, USA (not re-checked) | Third-party inference; owns no GPUs. Private Mode → Tinfoil | Standard: NanoGPT + provider. Private Mode (text only): nobody at NanoGPT | Standard: not E2EE. Private Mode: browser/proxy → Tinfoil. History in browser; optional passkey sync |
| **Duck.ai** | DuckDuckGo, USA | OpenAI, Anthropic, Azure OpenAI, Mistral, together.ai + Tinfoil for two open models | DDG servers receive plaintext, embed vs WildChat, categorise sample (~40 topics) with hour/model/plan/platform/country. Model co reads without IP/account. Tinfoil models: Tinfoil can't read, DDG still sees first | Not E2EE. Optional Sync & Backup E2EE; share links device-encrypted, expire 48h |
| **Kagi Assistant** | Kagi Inc., Palo Alto CA; public benefit corp since 2024 | Anthropic (Bedrock), OpenAI (Azure), Mistral etc. Owns no GPUs | Kagi + model co; no account IDs to provider | Not E2EE; at-rest not described |
| **DreamFort** | OpenGradient, NY USA (not re-checked); $OPG testnet | OHTTP relay → AWS Nitro gateway → OpenAI/Anthropic/Google/xAI/media | Model co reads content. Relay: IP not content. Gateway: content not IP | Device → gateway TEE; not protected beyond |
| **Bearly** | Bearly AI. HQ not stated | Frontier model cos; owns no GPUs | Model co reads. Bearly: no account/IP to provider; keeps no copy. Switch for checked ZDR routes | Optional E2EE for *stored* chats/files (per-chat keys). AI step not E2EE |
| **Secret Chat** | OPOSSUM DOO, Herceg Novi, Montenegro | Proxy to OpenAI, Anthropic, Google, xAI, DeepSeek, Perplexity; abliterated host not stated | Model co + Secret Chat in transit; delete on collect or ≤24h claimed | History in browser; otherwise not stated |
| **Ask Safely** | SafeLife Inc. (DE corp), Minneapolis MN | Anthropic (Claude); Brave search | Anthropic + Ask Safely | Transit + at rest; not E2EE |
| **Proton Lumo** | Proton AG, Switzerland / Europe | Proton's own European GPUs | Proton decrypts to run model; says no logs. History zero-access | User-to-Lumo encryption (decrypt on Proton GPUs) — **not** E2EE. History zero-access |
| **notrack.ai** | YOURSEOBOARD LLC, Tampa FL | Own GPUs; DC owner not stated | Operator can read | Not stated |
| **xPrivo** | Restoflix, Luxembourg | Hetzner, Netcup, Scaleway, TensorX, Lyceum, OVH; Pro may use Gemini etc. | Operator + host; claims immediate clear. Pro: notes US CLOUD Act can apply to external models | Not E2EE; history in browser |
| **FreedomGPT** | FreedomGPT Inc. (Age of AI). HQ not stated | Hosted providers; separate offline desktop on-device | FreedomGPT + chosen provider; policy: no expectation of privacy | Cloud not stated; offline on-device |

---

## Models, sealed hardware, what you can check

Condensed from the deep-dive tables (full detail in PDF pp. 8–9).

| Product | Models | Sealed hardware (TEE) | User can verify? |
|---|---|---|---|
| Confer | Unnamed open-weight only | Yes — Confer sealed VMs | Yes — app attestation + reproducible builds + Sigstore log |
| Tinfoil | Open-weight catalogue (gpt-oss, Kimi, GLM, etc.) | Yes — Tinfoil confidential CPU/GPU | Yes — SDKs/CLI check proof, Sigstore, key every connection |
| Maple | Open-weight via partners | Yes — Maple Nitro + partner sealed GPUs (Tinfoil, Continuum) | Partial — verifies Maple enclave, which verifies GPU |
| Privatemode | Open-weight (e.g. GLM) | Yes — EU confidential infra | Yes with SDK/proxy/self-host; weaker on hosted web / proxyless API |
| NEAR AI | 65 models: 16 sealed, 49 Incognito frontier | Yes for 16 | Yes for sealed (per-response proof + OSS verifier); no for Incognito |
| Venice | Wide open + frontier + uncensored media | Optional Pro TEE (NEAR AI Cloud, Phala) + E2EE text | Only Pro TEE/E2EE text; default unverifiable |
| NanoGPT | Broad aggregator + crypto | Private Mode text via Tinfoil | Yes in Private Mode (receipt); no on standard |
| Duck.ai | Frontier + open; 2 models on Tinfoil | Partial (two models) | No overall; DDG sees plaintext first even on Tinfoil models |
| Kagi Assistant | Frontier via providers | No | No |
| DreamFort | Frontier + uncensored media | Gateway in Nitro; models outside | Partial (gateway only) |
| Bearly | Multi-frontier | No | No for AI step |
| Secret Chat | Frontier + abliterated | Not stated for abliterated | No |
| Ask Safely | Claude | No | No |
| Proton Lumo | Own open stack (Lumo / Apertus / Qwen / GLM class) | No today; promised | No |
| notrack.ai | "Own" open-weight | No | No |
| xPrivo | Own + Pro external (e.g. Gemini) | No | No |
| FreedomGPT | Hosted picker + offline downloadable | No (offline is local) | Offline inspectable |

---

## What is stored, training, sign-up, third parties, incidents

| Product | Stored / keys | Training | Sign-up / IP | Third parties | Incidents / criticisms |
|---|---|---|---|---|---|
| Confer | Server holds encrypted blobs; passkey-derived keys | Not for training (claimed) | Account via passkey; Stripe | Stripe; GPU owner unnamed | No audit; HQ/GPU owner/log retention not stated |
| Tinfoil | Encrypted backups; security/ops logs ≤90 days incl. IP | Not for training | Account; IP in logs | Exa, context.dev (search ZDR) | SOC 2 claimed, report not seen |
| Maple | Encrypted chats | Not for training (claimed) | No email option; Bitcoin | AWS, Tinfoil, Continuum | Unconfirmed zoan.space key-handling allegations |
| Privatemode | Trust page lists metadata fields + retention | Not for training | Business-oriented | Scaleway, Lyceum; Cloudflare on hosted web | ISO 27001 + BSI C5 |
| NEAR AI | Gateway credits / shared traces | Per model path | Not fully stated | Model cos for Incognito | **Nov 2026 security breach** exposed some data; consumer chat deprecated |
| Venice | Per mode; E2EE disables search/memory | Partners barred by contract (claimed) | Account; crypto/tokens | Baseten, DeepInfra, Fireworks, Parasail, NEAR AI, Phala, frontier | Nov 2026: overstated labels; withdrew self-hosted claim; E2EE design disputed |
| NanoGPT | Browser history default; optional passkey sync | Varies by route | No account usable; crypto | Many providers; Tinfoil in Private Mode | Tests own providers with decoys (differentiator) |
| Duck.ai | Optional E2EE sync; embeddings vs WildChat; topic samples | No training on chats (claimed) | No account free | OpenAI, Anthropic, Azure, Mistral, together.ai, Tinfoil | Anonymous ≠ confidential |
| Kagi Assistant | Threads on Kagi account; providers ≤30 days retention table | Per Kagi policy | Kagi account | Bedrock, Azure, Mistral etc. | — |
| DreamFort | Per privacy page | Per providers | Guest + paid | Relay + gateway + model/media cos | Homepage overstates vs privacy page |
| Bearly | Optional E2EE storage | Per providers | Account | Frontier providers | — |
| Secret Chat | Browser history; delete ≤24h claimed | Not stated | Crypto/card via Volet | Frontier + abliterated hosts | Thin docs |
| Ask Safely | Auto-delete timer | Anthropic processes | Account | Anthropic, Brave Search | SOC 2 claimed; policy page errors; report not seen |
| Proton Lumo | Zero-access history; Proton says no logs | No train except opt-in Apertus thumbs-down → ETH Zurich / EPFL | Guest or Proton account | Unnamed search partners; ETH/EPFL for feedback | "Fully open source" / E2EE wording criticised (reviewers, European Open Source AI Index) |
| notrack.ai | Chats, IP, country, browser 30 days; user-ID cookie; images → text desc; self-hosted analytics | Not stated | No account free | None named for AI (own model) | Homepage "keeps nothing" **contradicts** privacy policy |
| xPrivo | Claims no logs; history in browser | Not stated | No account; Pro license key | EU hosts; in-house ads free; external models Pro | No audit; some criticism of DeepSeek use |
| FreedomGPT | Policy allows collect/store incl. voice | Policy allows develop services + tailored content/ads | Can start without account | Chosen model providers | Policy: **"No Expectation of Privacy"**; archived FNT token complaints |

---

See also: [feature matrix](private-ai-chats-features.md) · [pricing](private-ai-chats-pricing.md) · [profiles](private-ai-chats-profiles.md).
