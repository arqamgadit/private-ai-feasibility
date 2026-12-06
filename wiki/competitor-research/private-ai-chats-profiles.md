# Private AI chats: competitor profiles (17)

[Back to deep-dive hub](private-ai-chats-deep-dive.md) · [Wiki home](../README.md)

Source: PureSquare deep dive, **3 December 2026** ([PDF](sources/Private-AI-competitors-deep-dive-2026-12-03.pdf)). Each profile: what it is, who runs it, how it works, features, privacy in full, messaging, strengths, weaknesses, best suited for, evidence quality.

Also see earlier wiki teardowns: [Venice](venice-ai-teardown.md), [Proton Lumo](proton-lumo-teardown.md), [clean assistants incl. Duck.ai](clean-private-assistants.md).

---

## 1. Confer

**What it is.** End-to-end encrypted AI chat (launched Dec 2025) designed to feel like ChatGPT.

**Who runs it.** Confer, founded by Moxie Marlinspike (Signal). Mar 2026: also announced work to put Confer tech under Meta AI while Confer stays independent.

**How it works.** App opens encrypted session with a confidential VM; hardware-signed proof is checked against a public Sigstore transparency log. Whole server filesystem measured; images reproducible via nix/mkosi. History/memory/folders keyed from passkey. Code in separate confidential workers.

**Features.** Chat, web search, photo/file attachments, encrypted memory, folders with files/instructions, on-device iPhone dictation, Gmail/Drive/Calendar connectors on-device, email/calendar actions with approval. Web + iPhone only.

**Privacy in full.** Open-weight on Confer sealed servers — no outside model co. Device encrypts so only verified sealed env decrypts. Confer claims it cannot read or train. Passkey-derived storage. App checks proof automatically. **Not stated:** HQ, GPU owner, log retention. No independent audit. Stripe payments.

**Messaging.** "Private AI so you can think out loud. Off the record." / "We can't read your conversations, use them to train AI, or hand over plaintext we don't have."

**Strengths.** Best design/transparency; credible founder; reproducible builds; on-device connectors.

**Weaknesses.** $34.99/mo; no Android/desktop; unnamed open models only; no audit; repos without OSS licence; uneven passkey on Windows/Linux; founder attention shared with Meta.

**Best for.** Privacy-literate / journalists / at-risk on iPhone who value proof over model power.

**Evidence.** Verified from blog, GitHub, App Store, TechCrunch, WIRED. Site JS-only — pricing from App Store and third-party (incl. competitor Morse).

---

## 2. Tinfoil

**What it is.** Verifiable private inference: $20 chat, API, enclave containers, agent "Bunkers".

**Who runs it.** Tinfoil, Inc., California.

**How it works.** Open models in confidential VMs on Tinfoil CPUs/GPUs. SDKs (Python, JS, Go, Swift, Kotlin, …) + CLI verify hardware proof, Sigstore build, measurements, encryption key every connection — refuse on failure. Weights pinned in published config repos. Search from enclave to Exa / context.dev under ZDR.

**Features.** Chat with projects, search, doc upload, STT, sync (web + iOS). API: search, docs, embeddings, speech, safety classifiers. Containers and Bunkers for apps/agents.

**Privacy in full.** Open-weight in sealed HW; decrypt only inside enclave. Safety in Chat sends Tinfoil only a one-bit flag + conversation ID. Ops/security logs ≤90 days incl. IP. Sub-processors at trust.tinfoil.sh. No training. SOC 2 Type II claimed — report not seen. Encrypted chat backups.

**Messaging.** "A powerful AI assistant that keeps all your data private." Publishes its own rival comparison table.

**Strengths.** Most complete public verification story; sealed backbone for Duck.ai "zero provider visibility", NanoGPT Private Mode, some Maple models.

**Weaknesses.** Small consumer footprint; no Android; open models only; web app's checking code served by Tinfoil itself.

**Best for.** Devs/businesses needing verifiable API; technical private-chat users.

**Evidence.** Verified from pricing, FAQ, privacy, terms, GitHub (3 Dec 2026). Competitor table is Tinfoil's claim.

---

## 3. Maple (OpenSecret)

**What it is.** Consumer private AI on every platform; Maple Work desktop agent; team plan; API proxy.

**Who runs it.** OpenSecret → Maple Privacy Labs, Austin TX (not re-checked).

**How it works.** App checks AWS Nitro proof (Amazon-signed), compares PCR0 to built-in list + signed public history. Maple enclave then checks model GPU enclave (Tinfoil etc.) before forwarding. Maple states users do **not** check the model enclave directly.

**Features.** Chat, search, image/doc upload, voice, Maple Work, Maple Proxy API. iPhone, Android, Mac, Windows, Linux. Usage shown in dollars.

**Privacy in full.** Encrypt device → Maple Nitro → sealed GPUs (Tinfoil, Continuum). Claims nobody at Maple/Amazon/hosts can read; chats stored encrypted. Account = ID + password, no email; Bitcoin OK; IP not hidden. No training. No audit yet (working toward SOC 2). **Unconfirmed** zoan.space (1 Dec 2026, AI-written) alleges: Amazon KMS could let admin decrypt; host key injection; 178 older measurements on rollback list; Kagi search default leaks queries; single signing key. No Maple response found.

**Messaging.** "Maple cannot see your chats." / "Check the enclave yourself."

**Strengths.** Best cross-platform among verifiable; honest "what the check does not prove"; anonymous accounts.

**Weaknesses.** Trust through Maple AWS + one signing key; no audit; unconfirmed review above.

**Best for.** Privacy-minded consumers and small teams wanting polished apps + Bitcoin.

**Evidence.** Verified from proof/pricing/GitHub. Audit allegations unverified.

---

## 4. Privatemode (Edgeless Systems)

**What it is.** "Always encrypted" AI API + web app for business; coding, Office, STT.

**Who runs it.** Edgeless Systems GmbH, Bochum, Germany.

**How it works.** Client SDK/proxy checks Contrast Coordinator + AI workers, agrees key with Secret Service, encrypts to vLLM workers in confidential envs on Scaleway/Lyceum. Public source; reproducible builds.

**Features.** OpenAI- and Anthropic-compatible API; web chat + uploads; embeddings; STT; confidential coding; Office add-in; Enterprise SSO.

**Privacy in full.** EU-only (Scaleway FR, Lyceum DE). SDK/proxy: neither Edgeless nor hosts can read. Hosted web: also trust Edgeless + Cloudflare; proxyless API: no client check. Prompts/responses not kept; metadata (IP, timestamp, API key, token counts) ≤90 days; some headers plain. No training. **ISO 27001** + **BSI C5:2026** "very strong"; Big Four reports on request. German IT Security Award 2026.

**Messaging.** "The always encrypted AI service." / "Compliance enforced by technology, not contracts."

**Strengths.** Most certifications; EU-only; public reproducible source.

**Weaknesses.** Not consumer; no mobile; smaller model choice.

**Best for.** EU-regulated businesses, secrecy-bound professions, GDPR-minded developers.

**Evidence.** Verified from trust/compliance/architecture docs.

---

## 5. NEAR AI

**What it is.** Confidential-inference cloud + agent platform from the NEAR blockchain team.

**Who runs it.** Jasnah Inc. dba NEAR AI. Jurisdiction not stated.

**How it works.** Sealed models on Intel TDX + NVIDIA confidential GPUs; each response carries proof checkable with OSS verifier. Catalogue 65 models: 12 own sealed, 4 attested third-party, rest "Incognito" (OpenAI/Anthropic/Google/xAI…) where model co still processes. Also powers Brave Leo encrypted model and some Venice TEE models.

**Features.** API; NEAR AI Gateway (macOS linking Claude Code/Codex/OpenCode); IronClaw / hosted OpenClaw agents. Consumer Private Chat **deprecated** per incident report.

**Privacy in full.** Sealed 16: nobody at NEAR AI; client-held keys; verifiable. Other 49: model co reads. Gateway credits for shared session traces. **Nov 2026:** SGLang flaw → RCE; ~100 users' account details + data from 18 older agents outside sealed HW taken; requests on one server 8 Nov (incl. confidential) could have been observed; two IronClaw/OpenClaw servers exposed. Direct endpoints end 6 Dec 2026. Runtime/verifier OSS; no audit found.

**Messaging.** "Private AI inference you can verify." / "0 TEE operator access, by design."

**Strengths.** Open code; per-request proof; customers like Brave and Phala.

**Weaknesses.** Most catalogue not private; homepage "65 models, 11 private" vs 16 in catalogue; serious Nov 2026 breach; crypto-ecosystem orientation.

**Best for.** Developers building agents wanting attested open-model API.

**Evidence.** Verified from incident report (updated 25 Nov 2026), catalogue, Gateway announcement.

---

## 6. Venice

**What it is.** Best-known "private and uncensored" AI studio: text, image, video, music, characters, API.

**Who runs it.** Venice.ai, Erik Voorhees, Wyoming (not re-checked).

**How it works.** All via Venice proxy. Four modes: Anonymous → frontier (may store); Private (default) → Venice/partner GPUs under ZDR (Nov 2026 founder: Baseten, DeepInfra, SpaceXAI); TEE → NEAR AI Cloud / Phala; E2EE → client encrypt to sealed env. TEE/E2EE Pro-only, text-only.

**Features.** Chat, search, uploads, image (incl. adult), video/music on credits, TTS, characters, memory, agentic chat, API, MCP, iOS/Android.

**Privacy in full.** Default Private: Venice/partner can read — contractual promise, no proof. Anonymous: frontier may store. Only Pro TEE/E2EE text offer proof; Nov 2026 review disputed Phala decryption path. History in browser; videos temporary until download. No account for basic use, but privacy policy (eff. 26 Nov 2026) collects IP/metadata for non-accounts. Email or crypto wallet; public keys of crypto payers recorded. Google Analytics + ad partners; BytePlus for likeness. No audit.

**Messaging.** "Private, unrestricted AI for everyone." / "Every Venice user gets anonymous and private AI by default."

**Strengths.** Media breadth; uncensored positioning; community; crypto/tokens.

**Weaknesses.** Nov 2026: KTibow traced 14/18 image models to partners; Venice withdrew "self-hosted" (GitHub PR 937). zoan.space (AI-written) alleges E2EE web flaw and wrong Qwen weights — low-quality, not reproduced.

**Best for.** Creators/crypto users wanting uncensored media more than verifiable privacy.

**Evidence.** Mixed — own pages for modes; incidents from researcher, news, founder.

*(Deeper company teardown already in [venice-ai-teardown.md](venice-ai-teardown.md).)*

---

## 7. NanoGPT

**What it is.** PAYG aggregator of almost every model; crypto; optional verifiable Private Mode.

**Who runs it.** NanoGPT LLC, USA (not re-checked).

**How it works.** Runs no models. Standard → third parties (NanoGPT can see text). Private Mode (Jun 2026): browser/local proxy verifies Tinfoil, encrypts before NanoGPT sees anything; returns receipt for OSS verifier.

**Features.** Text/image/video/voice, search, memory, projects, API, personal-data redaction/secret masking, local history, passkey sync.

**Privacy in full.** Standard: NanoGPT + provider; ZDR best-effort. Private Mode: text only; excludes attachments/search/tools; only Tinfoil enclave reads; receipt-verifiable. Browser history default; optional passkey sync. IP not attached to prompts. Optional API logging 1–30 days. No account (generated ID); crypto; 5% off Nano. Sub-processors: Vercel, Fly.io, Stripe, BTCPay, Nanswap. No audit.

**Messaging.** "Private by design, from local chat history to end-to-end encrypted enclaves."

**Strengths.** Most candid privacy docs; low cost; no account; Nano discount; tests own providers with decoys.

**Weaknesses.** Privacy varies by route; Private Mode narrow; many sub-processors.

**Best for.** Crypto/power users who want every model and choose privacy per request.

**Evidence.** Claimed but detailed; verifier published, not run in this research.

---

## 8. Duck.ai (DuckDuckGo)

**What it is.** Free anonymous frontier chat, bundled into DuckDuckGo subscription.

**Who runs it.** DuckDuckGo, USA.

**How it works.** DDG calls OpenAI/Anthropic/Mistral/Azure/together.ai stripping IP/metadata. Providers: no train, delete ≤30 days, ≤1h prompt cache. Two free models (gpt-oss-120b, Gemma 4 31B) in Tinfoil enclaves — "zero provider visibility". DDG embeds each message vs WildChat and categorises a random sample before discard.

**Features.** Chat, search+citations, uploads, image gen, voice chat/dictation, encrypted sync/share links, no account. Mobile via DDG apps.

**Privacy in full.** Model co reads prompt without IP/account. DDG servers see plaintext; embeddings + ~40-topic sample with hour/model/plan/platform/country. Uploads scanned for CSAM by third party. Tinfoil models: Tinfoil can't read, **DDG still sees first**. History on device; optional E2EE Sync & Backup; share links expire 48h. Voice via encrypted relay. No audit/user-side proof.

**Messaging.** "Chat privately" with ChatGPT etc. "without being tracked".

**Strengths.** Biggest privacy brand; low friction; candid privacy page; **VPN+AI subscription bundle**.

**Weaknesses.** Providers + DDG read prompts; no verification; paid models need subscription.

**Best for.** Casual privacy users wanting frontier models free, no account.

**Evidence.** Claimed; well documented on DDG help.

*(Also covered in [clean-private-assistants.md](clean-private-assistants.md).)*

---

## 9. Kagi Assistant

**What it is.** Multi-model assistant inside paid Kagi Search.

**Who runs it.** Kagi Inc., PBC since 2024, Palo Alto (founded 2018).

**How it works.** Forwards without account IDs; publishes provider API retention table.

**Features.** Chat grounded in Kagi Search; Quick/Research modes; flagship models on Ultimate; threads in folders; share/export.

**Privacy in full.** Kagi + model cos (Anthropic/Bedrock, OpenAI/Azure, Mistral…) can read. Providers keep API data ≤30 days; Anthropic flagged prompts 2 years. Threads delete after 24h inactivity by default. No train (claimed). Privacy Pass anonymises **Search only**, not Assistant — chats tied to account. Bitcoin via OpenNode. No TEE, no audit.

**Messaging.** "No ads, no tracking, no noise… fully funded by its users."

**Strengths.** Search grounding; wide models; non-ad business model.

**Weaknesses.** Account-tied; no technical control over providers.

**Best for.** Existing Kagi subscribers wanting good answers with limited exposure.

**Evidence.** Claimed; help + pricing checked.

---

## 10. OpenGradient (DreamFort)

**What it is.** Privacy-branded app for frontier chat, image/video, local agent. OpenGradient also runs blockchain verifiable-inference network. Backed by NEAR co-founder Illia Polosukhin.

**Who runs it.** OpenGradient, New York (not re-checked).

**How it works.** Device encrypts to Nitro gateway via OHTTP relay: relay sees IP not content; gateway sees content not IP; then OpenAI/Anthropic/Google/xAI/media see content.

**Features.** Frontier chat; image/video studio; face-swap "ReCast" + public creator feed; on-device local agent; iOS/Android.

**Privacy in full.** Model co reads prompts; provider retention applies. Relay can't read content; gateway TEE + OSS checkable, can't see IP. History local; OpenGradient holds account/email/billing. Guest OK; Google or crypto wallet; USDC. Training position not stated. No audit.

**Messaging.** Homepage: "nothing recorded, nothing tied to your profile" / decrypted "only… inside attested secure enclaves". Privacy page: "The model provider still sees the request content".

**Strengths.** Only frontier relay here with verifiable gateway + OHTTP; honest limits section; crypto wallet signup.

**Weaknesses.** Homepage overstates; no audit; public social feed vs privacy promise.

**Best for.** Frontier + uncensored media without linking requests to identity.

**Evidence.** Claimed; privacy architecture + open gateway code checked.

---

## 11. Bearly

**What it is.** Multi-model productivity app with privacy settings, desktop apps, teams.

**Who runs it.** Bearly AI. HQ not stated.

**How it works.** Frontier providers get no name/account/IP. Switch limits to Bearly-verified ZDR routes. Optional E2EE stores chats/files on user devices.

**Features.** Chat, research, image, video, voice, projects, Routines, Council, API; Mac/Windows/Linux/iOS/Chrome; SSO + SCIM for business.

**Privacy in full.** Model co reads every prompt. Bearly: no name/account/IP to provider; no copy; no train. Optional E2EE for storage (per-chat keys, device approval) — AI step not E2EE. Per-model ZDR badges. Account + card required. Generic privacy policy; no audit.

**Messaging.** "Every major AI. Privacy on." / "We don't show ads, train AI on your chats, or sell your data."

**Strengths.** Clear model labelling; wide platforms; E2EE history option; scheduled Routines (unique).

**Weaknesses.** Providers read everything; higher tiers sell "People Search" prospect lists; generic policy.

**Best for.** Pros/teams wanting many models with sensible privacy defaults.

**Evidence.** Claimed; product + ZDR docs checked.

---

## 12. Secret Chat

**What it is.** Small multi-model aggregator with "AI Council" answer comparison.

**Who runs it.** OPOSSUM DOO, Herceg Novi, Montenegro.

**How it works.** Anonymous proxy forwards prompts word-for-word; on Secret Chat servers only in transit; delete ≤24h. History in browser.

**Features.** Chat, AI Council, image/video, slide/chart/doc generators, projects, prepaid balance. Web only.

**Privacy in full.** Model cos (OpenAI, Anthropic, Google, xAI, DeepSeek, Perplexity) + Secret Chat in transit can read. Logs incl. IP 30 days. Images → TinyPNG compression. Free: no signup; paid: email. Crypto/card via Volet. Not E2EE; no TEE; no audit.

**Messaging.** "Private AI for Professionals: Confidential and Anonymous Chatbot."

**Strengths.** No profile; browser history; crypto; clear sub-processor list.

**Weaknesses.** Providers read everything; tiny company; no apps; "Confidential" overstates.

**Best for.** Frontier without identity link; pay per use.

**Evidence.** Claimed; privacy policy + company details checked.

---

## 13. Ask Safely

**What it is.** Was private Claude chat; now "the AI app that protects you from scams".

**Who runs it.** SafeLife Inc. (Delaware), Minneapolis; founder Mike Ebener.

**How it works.** Claude via Anthropic. Auto-delete timer (8h / 7d default / 30d). Kept facts → user-controlled Knowledgebooks.

**Features.** Chat; scam checks (texts, emails, links, numbers); Brave search; uploads; Deep Research; voice on Expert.

**Privacy in full.** Anthropic + Ask Safely read every prompt (Anthropic API terms). Transit + at-rest encryption, not E2EE. Auto-delete after chosen period; Knowledgebooks until user deletes. Account required; Brave gets search queries. No ads (claimed); training not stated. SOC 2 Type II claimed — report not seen; privacy policy page errored.

**Messaging.** "Pay with money, not your data." / "Full AI capability, full privacy. No trade-off."

**Strengths.** Clear niche for less technical users; simple deletion; claimed SOC 2.

**Weaknesses.** "Full privacy" overstates a timer; Claude only; no anonymity.

**Best for.** Less technical users wanting scam checker + forgetting assistant.

**Evidence.** Claimed; FAQ/pricing checked; privacy policy unloadable.

---

## 14. Proton Lumo

**What it is.** Proton's AI assistant inside the Proton privacy ecosystem.

**Who runs it.** Proton AG, Switzerland; European servers Proton controls.

**How it works.** App encrypts prompt to Proton GPU public key ("user-to-Lumo encryption"); server decrypts, runs open models, replies. History zero-access encrypted. No TEE, no proof today.

**Features.** Chat, optional search, uploads, image gen/edit, projects; iOS/Android/desktop/web; business plans.

**Privacy in full.** Proton can technically read prompts at inference; claims no logs. History unreadable to Proton. CEO told WIRED: not E2EE; promised sealed hardware "in the next year or two". Own European GPUs — no outside model co. Opt-in Apertus 1.5 thumbs-down → ETH Zurich / EPFL (may train that model). Optional search via unnamed partners (off by default). Guest use OK. Apps only OSS (GPL-3.0); no audit.

**Messaging.** "Zero-access encryption" for stored conversations. "Lumo's code is fully open source." "Built and based in Europe."

**Strengths.** Trusted brand; polished apps; cheap Plus; European jurisdiction.

**Weaknesses.** Apps-only OSS; European Open Source AI Index: "least open open AI assistant"; encryption wording questioned.

**Best for.** Proton users wanting convenient assistant on a policy promise.

**Evidence.** Claimed; Proton pages, GitHub, independent reviews.

*(Deeper teardown: [proton-lumo-teardown.md](proton-lumo-teardown.md).)*

---

## 15. notrack.ai

**What it is.** Uncensored, accountless chat on one in-house model.

**Who runs it.** YOURSEOBOARD LLC, Tampa FL (named in terms, not privacy policy).

**How it works.** Own GPUs; open-weight model it calls its own; no third-party AI provider.

**Features.** Chat, search, photo/file input, read-aloud, multi-agent debate, avatars; Android/iOS.

**Privacy in full.** Operator can read. Policy: chats, IP, country, browser 30 days + user-ID cookie; images → text description; self-hosted analytics. No account free. Base model undisclosed; closed source; no audit; training not stated.

**Messaging.** "Uncensored AI Chat. Free, Private, Nobody's Watching*." / "notrack.ai keeps nothing."

**Strengths.** No account; no third-party trackers; own hardware.

**Weaknesses.** Homepage contradicts policy; undisclosed model; small SEO firm operator.

**Best for.** Casual uncensored chat without signup — **not** for trust-sensitive buyers.

**Evidence.** Claimed; contradicted by own policy.

---

## 16. xPrivo

**What it is.** European accountless AI chat + search; open-source client.

**Who runs it.** Restoflix, Luxembourg (per European Alternatives).

**How it works.** European hosts (Hetzner, Netcup, Scaleway, TensorX, Lyceum, OVH…); "immediately cleared without any logs". Pro "Shield" → external models (e.g. Gemini); xPrivo notes US CLOUD Act can apply.

**Features.** Chat; private European search index; doc/image analysis; experts; workspace; self-hostable AGPL client with own keys.

**Privacy in full.** Operator + hosts can read prompts. Clear/no-logs claim unverifiable. Pro: external models receive prompts. No account; Pro = license key; history in browser. Free: in-house non-targeted ads. Training not stated; no audit/TEE. Client OSS + self-hostable.

**Messaging.** "Not even xPrivo can access your chat history." / "European to the Core."

**Strengths.** European-only stack; honest CLOUD Act caveat; self-hostable client.

**Weaknesses.** No audit; ad-funded free; small model set; DeepSeek use criticised. Pro price not verified (site HTTP 403).

**Best for.** European users wanting no-account chat with a GDPR story.

**Evidence.** Claimed; site read via fetch tool after 403.

---

## 17. FreedomGPT

**What it is.** ~400-model aggregator with creative tools + older OSS offline desktop app.

**Who runs it.** FreedomGPT Inc. (Age of AI). Jurisdiction not stated.

**How it works.** Hosted → providers. Separate desktop runs local models offline.

**Features.** Chat, Photo Studio, video, roleplay, story writing; iOS/Android/Mac/Windows.

**Privacy in full.** Cloud: FreedomGPT + chosen provider can read. Policy: **"no expectation of privacy"**; may collect/store incl. voice; may use for develop services + "tailored content and ads". FAQ: do not assume anonymity or ZDR. Can start without account. Offline mode: on device. No audit.

**Messaging.** "One subscription for every AI. Private, open, and built with our community."

**Strengths.** Huge catalogue; free start; genuine offline option.

**Weaknesses.** Marketing vs policy conflict; archived FNT token/mining complaints.

**Best for.** Hobbyists wanting many models or offline — **not** privacy-sensitive work.

**Evidence.** Policy contradicts marketing; policy/FAQ/token page checked.

---

## Messaging: claims vs reality {#messaging-claims-vs-reality}

| Product | Headline claim | Positioning | Match? |
|---|---|---|---|
| Confer | "Off the record." / no plaintext to hand over | Verifiable privacy | Yes — design + code |
| Tinfoil | Keeps all your data private | Verifiable privacy | Yes — strongest public evidence |
| Maple | Cannot see your chats | Verifiable privacy | Largely — chained trust; audit claims unconfirmed |
| Privatemode | Always encrypted | Verifiable B2B | Yes with SDK; weaker hosted web |
| NEAR AI | Private inference you can verify | Verifiable infra | Sealed models only; Nov 2026 breach |
| Venice | Private, unrestricted for everyone | Privacy brand + uncensored/crypto | Partly — "self-hosted" withdrawn; default = contract |
| NanoGPT | Private by design… enclaves | Choice + anonymity | Yes — explains each route's limits |
| Duck.ai | Chat privately / without being tracked | Anonymity | Mostly — anonymity real; providers + DDG read content |
| Kagi Assistant | No ads, no tracking | Paid, user-aligned | Yes as stated; no stronger claim |
| DreamFort | Nothing recorded / tied to profile | Anonymity for frontier + media | Homepage overstates; privacy page accurate |
| Bearly | Every major AI. Privacy on | Productivity + settings | Yes for storage; AI step = providers |
| Secret Chat | Confidential and Anonymous | Anonymity | Anonymous yes; "Confidential" overstates |
| Ask Safely | Full AI, full privacy | Forgetting by default | Overstates — Anthropic still processes |
| Proton Lumo | Code fully open source | Privacy brand, European | No for "fully" — apps only |
| notrack.ai | Keeps nothing | Uncensored + anonymous | No — policy keeps chats/IP 30 days |
| xPrivo | Not even xPrivo can access history | European, no account | True for stored history; prompts read on servers |
| FreedomGPT | Private, open | Many models, uncensored | No — policy: no expectation of privacy |

---

See also: [privacy matrix](private-ai-chats-privacy.md) · [features](private-ai-chats-features.md) · [pricing](private-ai-chats-pricing.md).
