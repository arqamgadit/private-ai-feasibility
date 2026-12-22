# OpenRouter competitor analysis: zero data retention (ZDR)

[Back to wiki home](../README.md)

Research compiled **22 December 2026** from OpenRouter's documentation, blog, pricing page and privacy policy, after Arqam asked to add OpenRouter to our list of competitors. OpenRouter changes its provider tiers and policies often, so re-check before relying on this.

Interactive version: [PureSquare Private AI: competitor list](https://cursor.com/canvas/store-6d9201ae-7bc3-4f73-868f-a4721e776fc1/3891ad35-cb29-4538-bb8b-30797463a70c).

## Framing

OpenRouter ([openrouter.ai](https://openrouter.ai)) is a **developer model gateway and marketplace**, not a consumer chat app. Developers use one API key to reach many model providers, and OpenRouter routes each request, bills the developer and pays the provider. Earlier notes in this wiki treated it as a supply route ([page 4](../04-provider-comparison.md)) and as a channel for estimating Venice's API traffic ([discussion notes, 16 Nov 2026](discussion-notes-2026-11-16.md#openrouters-role)). It matters to us in three ways:

1. **Competitor for developers.** Its ZDR routing, audited Verified ZDR and confidential `:tee` endpoints sell private inference to developers, AI agents and businesses. That competes with a branded zero-retention developer API if we offer one.
2. **Possible supplier.** One integration gives access to many ZDR, Verified ZDR and `:tee` providers, with fallback between them.
3. **Benchmark.** Its Verified ZDR audits set a bar for how private-inference claims can be checked.

It is **not a direct rival for consumer subscribers**: it has a chat playground for comparing models, but no consumer private chat app was found.

## Key facts

| Item | Value | Source |
|---|---|---|
| What it sells | One API to 400+ models across many providers, with routing and privacy controls | OpenRouter, 19 Aug 2026 |
| Scale | More than 10 trillion tokens a day for over 10 million developers and companies (vendor claim) | OpenRouter, 19 Aug 2026 |
| Pricing | Provider list price, plus a fee when credits are bought: 5.5% on Standard, 8% on Business | Pricing page |
| ZDR cost | No ZDR surcharge found; Verified ZDR is free on every plan | Pricing FAQ; Verified ZDR post |
| Funding | $113M Series B, 28 May 2026, led by CapitalG | Series B announcement |
| Ownership | Stripe agreed to acquire OpenRouter on 19 Aug 2026; completion not confirmed | Stripe newsroom |
| ZDR demand | Accounts with ZDR enabled: 16% of tokens and 22% of spend, up from 9% of spend a year earlier | State of AI 2026 |

## 1. What ZDR means at OpenRouter

- ZDR means prompts and responses are not stored after processing. The stated exception is content flagged as potential child sexual abuse material (CSAM), which may be kept for review, reporting and legal preservation. OpenRouter announced CSAM screening of all requests, including ZDR traffic, on 27 October 2026.
- OpenRouter separates its own retention from providers' retention. It says it does not store prompts or responses unless the user opts in to private logging or to letting OpenRouter use inputs and outputs (a 1% discount), or content is flagged as potential CSAM. It keeps request metadata such as token counts and latency, and samples a small number of prompts for anonymous categorisation.
- Each provider endpoint falls into a data policy tier. Endpoints with no clear policy are treated as retaining and training on data.

### Provider tiers from 21 December 2026

| Tier | What it means |
|---|---|
| Provisional | New or unverified provider. Never ZDR, and off unless the customer opts in |
| Safety Retention | May keep prompts and responses, but only to detect, investigate and prevent abuse. Never used for training |
| Standard ZDR | The provider attests that it does not retain or train on prompts and outputs. OpenRouter tests it continuously with canary probes and fingerprinting |
| Verified ZDR | Standard ZDR plus a quarterly independent audit by an approved security firm, or a passed Stripe vendor security assessment for major clouds and labs. Modal is the first audited provider; Google Vertex, Amazon Bedrock and OpenAI qualify through the Stripe assessment |

OpenRouter launched Verified ZDR on **21 December 2026**, covering 127 models on day one, and says the tiers take effect on 24 December 2026.

## 2. How users turn ZDR on

- Account privacy settings, where ZDR can be enforced globally or per model group.
- Guardrails, which apply ZDR to particular API keys or organisation members and can only be stricter than the account setting.
- Per request, with `provider.zdr: true`. This can turn ZDR on for one request but cannot switch off an account or guardrail rule.
- When ZDR is enforced, the user chooses "ZDR only" or "Allow Safety Retention", separately for Google models and all other models. Since 18 October 2026, Google models on Vertex may keep flagged prompts for up to 90 days for abuse monitoring. With ZDR only, most Google models become unavailable.
- Self-serve accounts that have not chosen allow Safety Retention; enterprise accounts default to ZDR only.
- Bring your own key (BYOK): a key follows the same ZDR rules by default. A customer whose own provider agreement includes ZDR can declare it on the key.

## 3. Coverage

Counted from the public ZDR endpoint list on 22 December 2026.

| Measure | Count |
|---|---|
| Models on the public ZDR list | 419 |
| Models with at least one strict ZDR endpoint (not Safety Retention) | 376 |
| Endpoint rows on the list | 1,179 |
| Strict ZDR endpoint rows | 1,019 |
| Safety Retention endpoint rows | 160 |
| Providers with at least one strict ZDR endpoint | 65 |

OpenRouter's 21 December post counts 1,162 endpoints on the public ZDR list, out of 1,436 endpoints across 88 providers. The gap with the 1,179 rows above was not reconciled.

Notable strict ZDR routes: Claude through Amazon Bedrock and Google Vertex, GPT models through Azure, Grok through an `xai/zdr` endpoint as well as Bedrock and Vertex, and open models such as DeepSeek, Llama, Qwen, GLM, Kimi and Gemma on hosts including DeepInfra, Crusoe, Nebius, Together, Groq, Baseten and Modal. Venice is itself a ZDR provider on OpenRouter. Most Gemini models appear only with Safety Retention. Confidential providers on the list include Tinfoil, NEAR AI and Confidential AI.

## 4. Related privacy controls

| Control | What it does | Availability |
|---|---|---|
| Block providers that train on data | Account settings, separate for paid and free models, or per request | Not stated |
| Private input and output logging | Keeps prompts and completions in the customer's own logs. Off by default | Not stated |
| Verified ZDR only | Routes only to Verified ZDR providers | Every plan; enterprise admins can enforce it |
| Confidential `:tee` endpoints | Adding `:tee` to a model slug, or setting `provider.tee: true`, routes only to providers running the model in a hardware enclave. OpenRouter checks attestations and never falls back to a normal endpoint. OpenRouter still sees the request in plain text before sealing it, so this is not end-to-end encryption from the user's device | 16 models from NEAR AI, Chutes, Cohere and Tinfoil; no OpenRouter surcharge. Launched 21 Dec 2026 |
| EU and US in-region routing | Requests to `eu.openrouter.ai` or `us.openrouter.ai` are processed only in that region, or fail | Business and Enterprise |
| Private endpoints | Connects a model to a deployment in the customer's own provider account | Enterprise add-on |
| Managed policy enforcement, SSO and contractual SLAs | Organisation-wide controls | Enterprise |

## 5. Limits

- ZDR is a contractual promise backed by OpenRouter's canary tests and, for Verified ZDR, audits. It is not encryption from the user's device.
- ZDR narrows which providers can serve a request, so some models or cheaper providers may be unavailable. In-memory prompt caching is still allowed under ZDR.
- Plugins and tools such as web search follow their own data policies.
- CSAM screening applies to ZDR traffic.
- Media returned as signed download links is stored for up to about two days unless ZDR applies, in which case it is returned inline.

## 6. How it compares

| Player | Who it serves | Privacy basis | Independent check | Price basis |
|---|---|---|---|---|
| Venice AI | Consumers and developers | Modes from anonymous relay to contractual ZDR, TEE and end-to-end encryption | Controversy over Private-labelled models on outside hosts | Subscription, Pro $18 a month; API |
| Proton Lumo | Consumers in the Proton suite | Zero-access encryption for stored chats; live prompts decrypted on Proton's servers | Not recorded | Subscription, $12.99 a month |
| Duck.ai | Consumers, bundled with a VPN | Anonymised proxy; two open models in a TEE | Not recorded | Plus $9.99 |
| Brave Leo | Browser users | In-browser; GLM path in an attested TEE | Not recorded | $14.99 a month |
| ExpressAI | ExpressVPN customers | Enclaves for all models | Cure53 audit | Included in ExpressVPN tiers |
| Maple AI | Consumers | Client-side encryption and attested enclaves | Not recorded | Pro $20 a month; Max $100 |
| **OpenRouter** | Developers, agents and businesses | Contractual ZDR routing, Safety Retention choice, audited Verified ZDR, and `:tee` enclaves from OpenRouter to the provider | Quarterly independent audits for Verified ZDR; canary probes on every endpoint | Usage: provider list price plus 5.5% or 8% on credit purchases |

The other competitors sell private chat to end users. OpenRouter sells privacy controls to the developers and companies that build on models, and it carries Venice as one of its providers.

## 7. Implications for our product

These are options to explore, not decisions.

- **As a competitor.** Developers who want private inference can go to OpenRouter directly. If we offer a developer API, Verified ZDR and its audits are the benchmark we would be compared against.
- **As a supplier.** One contract and integration for many ZDR and `:tee` providers, and Verified ZDR could support a privacy claim that is easier to explain than contracts alone. Against that, it adds OpenRouter and Stripe to the prompt path, OpenRouter sees requests in plain text, and it adds a 5.5% or 8% fee on credit purchases. [Page 4](../04-provider-comparison.md) already notes that it "adds another company in the prompt path".
- **For consumers.** ZDR routing policies are clear to developers and compliance teams but hard for consumers to compare, and OpenRouter has no consumer app. Our strengths, consumer privacy trust and the PureVPN base, fit an end-user product better.

## Sources

All checked on 22 December 2026.

- [OpenRouter: Zero Data Retention](https://openrouter.ai/docs/guides/features/zdr)
- [OpenRouter: Introducing Verified ZDR (21 Dec 2026)](https://openrouter.ai/blog/announcements/verified-zdr)
- [OpenRouter: Securing the inference supply chain](https://openrouter.ai/blog/announcements/securing-the-inference-supply-chain/)
- [OpenRouter: Encrypted inference with :tee (21 Dec 2026)](https://openrouter.ai/blog/announcements/tee-encrypted-inference/)
- [OpenRouter: Data Collection](https://openrouter.ai/docs/guides/privacy/data-collection)
- [OpenRouter: Pricing](https://openrouter.ai/pricing)
- [OpenRouter: Privacy Policy](https://openrouter.ai/privacy)
- [OpenRouter: CSAM Screening (27 Oct 2026)](https://openrouter.ai/blog/announcements/csam-screening/)
- [OpenRouter: In-Region Routing](https://openrouter.ai/docs/guides/features/in-region-routing)
- [OpenRouter: BYOK](https://openrouter.ai/docs/use-cases/byok)
- [OpenRouter: State of AI 2026](https://openrouter.ai/state-of-ai-2026.md)
- [OpenRouter: Series B (28 May 2026)](https://openrouter.ai/announcements/series-b)
- [Stripe agrees to acquire OpenRouter (19 Aug 2026)](https://stripe.com/newsroom/news/stripe-agrees-to-acquire-openrouter)

## Open gaps

- Whether Stripe has completed the acquisition. Only the 19 August 2026 agreement was confirmed.
- Whether the 27 October CSAM screening is live. The ZDR page still describes it as a planned update.
- Why the endpoint count on the ZDR list (1,179 rows) differs from OpenRouter's 1,162.
- Whether ZDR routing works on the Free plan: the pricing table marks data policy-based routing as unavailable there, but the FAQ says every plan.
- Which plans include the setting that blocks providers that train on data, and private logging.