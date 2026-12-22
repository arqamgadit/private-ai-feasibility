# 13. Jurisdiction capability chart

[Back to wiki home](README.md)

**Research date:** 22 December 2026.

One row per location, showing how each legal factor bears on private, no-retention, adult-neutral AI with CSAM and criminal hard refusals. Built from the legal jurisdiction comparison of 22 December 2026.

Interactive view: [PureSquare Private AI: jurisdiction capability chart](https://cursor.com/canvas/store-6d9201ae-7bc3-4f73-868f-a4721e776fc1/3d1d99e4-dec0-4c6e-8625-0c7fa905861e).

> **Research for counsel, not legal advice.** Most cells come from the private Page "PureSquare Private AI: Legal Jurisdiction Comparison" (laws as of 22 December 2026) and the BVI Criminal Code text checked there. The criminal content and CSAM cells, and some data retention cells, come from new public-source research of 22 December 2026, cited in the notes and in the sources section. Where that research does not cover a factor for a location, the cell is grey and reads "Not assessed". All options are options to explore, not decisions.

## Contents

- [How to read the chart](#reading)
- [Capability matrix](#matrix)
- [Product use cases by location](#usecases)
- [Laws that apply from any location](#everywhere)
- [Notes and statutes by location](#notes)
- [Sources for the newly filled cells](#sources)
- [Gaps and inconsistencies in the source](#gaps)

<a id="reading"></a>

## How to read the chart

Finland, the Netherlands, Sweden, Switzerland, Norway and Ireland support the full use case for hosting: lawful adult content is not criminal, no prompt-logging duty was found, and data protection follows GDPR, the EEA or an EU-adequate law. For registration, Switzerland, the Netherlands and Finland have clear adult-content statutes, and the BVI is a reasonable operating option on its revised score of 76/100, with its broad obscenity offence (s. 284) still untested for AI replies. France, Germany, the UK, the US, Canada, Australia, Japan and Brazil are usable for hosting only with conditions, mostly age assurance, intelligence access or obscenity laws that can reach explicit material. Iceland, Singapore, Malaysia, India and the UAE have obscenity laws that can reach lawful adult content, India adds logging duties, and the BVI lacks GPU capacity for hosting.

| Status in factor columns | Meaning in a factor column | Meaning in a verdict column |
| --- | --- | --- |
| **Supports** (green) | Law or supply fits the use case | Usable |
| **Conditional** (amber) | Possible, but a duty, power or doubt applies | Usable with conditions, or avoid for practical reasons |
| **Blocks** (red) | Conflicts with the use case | Avoid |
| **Not assessed** (grey) | The research does not cover this factor here | Not assessed |

The use case assumed throughout: private chat on open models with no stored history; automated safety checks that run in memory and keep nothing; fewer refusals on lawful topics; neutral on lawful adult content (not marketed, not actively blocked); and hard refusals for CSAM, non-consensual intimate imagery, weapons help (especially CBRN) and malware.

<a id="matrix"></a>

## Capability matrix

*Rows are grouped by hosting outcome: usable, reasonable option, usable with conditions, then avoid. The short phrase in each cell gives the reason; statutes and detail are in the notes below.*

Each cell shows a **status word** (Supports, Conditional, Blocks or Not assessed) and the short phrase from the research. Verdict columns use the verdict label (for example **Usable**) before the score and note.

Filters on the interactive Page (all locations / registration / hosting; all columns / legal factors / verdicts) are not reproduced here; this table shows **all locations** and **all columns**.

| Location | Assessed for | Data retention / logging | Obscenity / adult content | Criminal content | CSAM | Government access | Privacy and transfers | Age assurance | GPU / TEE supply | Registration verdict | Hosting verdict |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Switzerland | Both | **Conditional** — VÜPF retention on telecoms and derived services; AI chat scope unconfirmed | **Supports** — SCC Art. 197 permits adult content for 16+ | **Supports** — Terrorism, weapons-instruction and NCII offences fit hard refusals | **Conditional** — CSAM criminal; broad provider reporting duty proposed, not law | **Conditional** — VÜPF surveillance revision pending | **Supports** — FADP; EU adequacy | **Not assessed** | **Conditional** — Moderate; TEE supply thinner | **Usable** — 86/100, recommended OpCo | **Usable** — 75/100, premium tier |
| Finland | Both | **Supports** — No prompt-logging duty found; DSA Art. 8 | **Supports** — Ch. 17 s. 18 targets children, violence, bestiality | **Supports** — Offences fit hard refusals; EU terror-content rules cover public hosting | **Supports** — CSAM criminal; no scanning or retention duty; EU CSAM Regulation not adopted | **Not assessed** — No specific power cited | **Supports** — GDPR | **Not assessed** | **Supports** — Strong: Nebius and others; H100/H200 | **Usable** — 79/100, strong Nordic alternative | **Usable** — 88/100, recommended primary |
| Netherlands | Both | **Supports** — No prompt-logging duty found; DSA Art. 8 | **Supports** — Consensual adult content lawful | **Supports** — Offences fit hard refusals; EU terror-content rules cover public hosting | **Supports** — CSAM criminal; no scanning or retention duty; EU CSAM Regulation not adopted | **Conditional** — Wiv 2017 cable interception (Art. 48) | **Supports** — GDPR | **Not assessed** | **Supports** — Strong: large hosting market, AMS-IX | **Usable** — 81/100, top EU alternative | **Usable** — 84/100, EU gateway |
| Sweden | Hosting | **Supports** — No prompt-logging duty found | **Supports** — Adult content lawful | **Supports** — Offences fit hard refusals; EU terror-content rules cover public hosting | **Supports** — CSAM criminal; no scanning or retention duty; EU CSAM Regulation not adopted | **Conditional** — Signals Intelligence Act 2008:717 on cross-border cable traffic | **Supports** — GDPR | **Not assessed** | **Supports** — Good: atNorth and others | **Not assessed** — Not assessed for registration | **Usable** — 82/100, strong Nordic alternative |
| Norway | Hosting | **Supports** — No prompt-logging duty found | **Supports** — Penal Code s. 317 covers offensive or degrading depictions only | **Supports** — Offences fit hard refusals; no duty found forcing retention or scanning | **Supports** — CSAM criminal; no scanning or retention duty found | **Not assessed** — Nine Eyes membership noted for context only | **Supports** — GDPR via EEA | **Not assessed** | **Conditional** — Moderate (unverified) | **Not assessed** — Not assessed for registration | **Usable** |
| Ireland | Hosting | **Supports** — No prompt-logging duty found | **Supports** — Adult pornography lawful; extreme-pornography ban being drafted | **Supports** — Offences fit hard refusals; EU terror-content rules cover public hosting | **Supports** — CSAM criminal; no scanning or retention duty; EU CSAM Regulation not adopted | **Not assessed** | **Supports** — GDPR | **Not assessed** | **Supports** — Strong hyperscale presence | **Not assessed** — Not assessed for registration | **Usable** |
| British Virgin Islands | Both | **Supports** — No logging or monitoring duty found | **Conditional** — s. 284 obscenity offence broad and untested for AI replies | **Supports** — Terrorism and NCII offences fit hard refusals; no provider duty found | **Supports** — CSAM criminal (Computer Misuse Act 2014 s. 14); no reporting duty found | **Not assessed** — Hosting access not assessed | **Conditional** — DPA 2021; no EU adequacy; transfer rules pending | **Not assessed** | **Blocks** — No meaningful GPU or TEE capacity found | **Usable** — 76/100 revised, reasonable operating option | **Avoid for practical reasons (no GPU capacity)** |
| France | Hosting | **Supports** — No prompt-logging duty found | **Conditional** — Lawful for adults; minors-access rules | **Supports** — Offences fit hard refusals; EU terror-content rules cover public hosting | **Supports** — CSAM criminal; no scanning or retention duty; EU CSAM Regulation not adopted | **Conditional** — Intelligence Act 2015 analysis of connection data | **Supports** — GDPR | **Conditional** — SREN law (2024) age checks on pornographic sites | **Supports** — Strong: OVHcloud and others | **Not assessed** — Not assessed for registration | **Usable with conditions** |
| Germany | Hosting | **Conditional** — IP-address retention law passed 18 Dec 2026 | **Conditional** — Lawful for adults; under-18 and age-verification rules | **Supports** — Offences fit hard refusals; EU terror-content rules cover public hosting | **Supports** — CSAM criminal; no scanning or retention duty; EU CSAM Regulation not adopted | **Not assessed** | **Supports** — GDPR | **Conditional** — JMStV closed user groups with age verification | **Supports** — Strong | **Not assessed** — Not assessed for registration | **Usable with conditions** |
| United Kingdom | Hosting | **Conditional** — IPA 2016 retention and capability notices | **Conditional** — Lawful for adults; some pornography criminal since 6 Nov 2026 | **Conditional** — OSA chatbot illegal-content duties proposed; consultation closes 26 Jan 2027 | **Conditional** — CSEA reporting to NCA for user-to-user services; proposed for chatbots | **Conditional** — IPA 2016; extraterritorial enforcement added 2024 | **Supports** — UK GDPR | **Conditional** — OSA Part 5 age assurance for published pornography | **Supports** — Strong | **Not assessed** — Not assessed for registration | **Usable with conditions** |
| United States | Hosting | **Supports** — No general content-retention mandate; preservation only on request | **Supports** — Lawful adult content protected speech | **Supports** — NCII criminal (TAKE IT DOWN Act); no monitoring duty found | **Conditional** — Report apparent CSAM to NCMEC; preserve reported material one year | **Blocks** — CLOUD Act 2018 and FISA s. 702 | **Conditional** — No federal comprehensive privacy law | **Not assessed** — State chatbot laws follow users | **Supports** — Deepest GPU and TEE supply | **Not assessed** — Not assessed for registration | **Usable with conditions** — 62/100, optional TEE overflow |
| Canada | Hosting | **Conditional** — C-22: metadata retention up to six months possible for designated providers | **Supports** — Consensual non-violent adult content generally lawful | **Conditional** — Terrorism and NCII offences; C-22 technical access powers for designated providers | **Conditional** — CSAM reporting and preservation duties; C-16 widens them, start date unconfirmed | **Conditional** — C-22 Lawful Access Act (Royal Assent 16 Dec 2026); Five Eyes | **Supports** — PIPEDA; EU adequacy for commercial organisations | **Not assessed** | **Supports** — Good | **Not assessed** — Not assessed for registration | **Usable with conditions** |
| Australia | Hosting | **Conditional** — DIS Standard s. 38: compliance records kept two years | **Conditional** — Lawful for adults; age-restricted material codes | **Conditional** — DIS Standard: prevent and detect pro-terror material in high-impact generative AI | **Conditional** — DIS Standard: detect known CSAM; compliance records two years | **Conditional** — Assistance and Access Act 2018; Five Eyes | **Supports** — Privacy Act 1988 | **Conditional** — Generative AI age-assurance duties | **Conditional** — Moderate | **Not assessed** — Not assessed for registration | **Usable with conditions** |
| Japan | Hosting | **Supports** — No prompt-logging duty found | **Conditional** — Penal Code Art. 175 reaches explicit uncensored sexual material | **Supports** — Terrorism preparation and revenge-porn offences fit hard refusals | **Conditional** — CSAM criminal; providers' best-efforts duty to prevent transmission; scope for AI chat unclear | **Not assessed** | **Supports** — APPI; EU adequacy | **Not assessed** | **Supports** — Good | **Not assessed** — Not assessed for registration | **Usable with conditions** |
| Brazil | Hosting | **Blocks** — Application providers keep access records six months | **Conditional** — Penal Code Art. 234 on obscene material; enforcement limited (unverified) | **Conditional** — Decree 12,975/2026 adds duties of care for application providers | **Conditional** — Report detected CSAM; keep content and user data six months | **Not assessed** — Marco Civil platform-liability change (2025) | **Supports** — LGPD; EU adequacy | **Not assessed** | **Conditional** — Moderate | **Not assessed** — Not assessed for registration | **Usable with conditions** |
| Iceland | Both | **Conditional** — Telecoms keep minimum traffic records six months; AI chat scope unclear | **Blocks** — Penal Code Art. 210 criminalises pornographic material | **Supports** — Offences fit hard refusals; no duty found forcing retention or scanning | **Supports** — CSAM criminal; no scanning or retention duty found | **Supports** — Low otherwise | **Supports** — GDPR via EEA | **Not assessed** | **Supports** — Strong renewable GPU capacity | **Avoid** — 53/100, statutory adult-law risk | **Avoid because of law** |
| Panama | Registration | **Conditional** — Law 51/2009: metadata retention by telecom providers; AI scope unclear | **Not assessed** — Penal Code Art. 184–189 cited, effect not stated | **Supports** — Terrorism and NCII offences fit hard refusals; no provider duty found | **Conditional** — CSAM criminal; Art. 189 duty to report knowledge of child sex offences | **Not assessed** — No specific power cited | **Conditional** — Law 81 of 2019; no EU adequacy | **Not assessed** | **Not assessed** — Not assessed; excluded from hosting | **Avoid** — 56/100, not recommended | **Not assessed** — Not assessed; excluded from hosting |
| Singapore | Both | **Conditional** — Telecom licence records, typically 12 months; AI service scope unclear | **Blocks** — Penal Code s. 292; 2025 amendments on electronic circulation | **Conditional** — OCHA directions can reach any online service provider | **Conditional** — Designated social media must detect CSAM; AI chat scope unclear | **Conditional** — Broad investigation powers | **Supports** — PDPA | **Not assessed** | **Supports** — Strong | **Avoid** — 47/100, avoid for adult neutrality | **Avoid because of law** — 46/100 |
| Malaysia | Hosting | **Not assessed** — Not assessed in detail | **Blocks** — Penal Code s. 292; CMA 1998 s. 211 | **Conditional** — ONSA harmful content includes indecent and terrorism content; AI chatbots named | **Conditional** — ONSA priority harmful content; preventive measures expected | **Not assessed** — Not assessed in detail | **Supports** — PDPA 2010 | **Not assessed** | **Supports** — Large and growing GPU capacity in Johor | **Not assessed** — Not assessed for registration | **Avoid because of law** |
| India | Hosting | **Blocks** — CERT-In 2022: 180-day logs for data centres | **Blocks** — IT Act s. 67 and s. 67A | **Conditional** — IT Rules 2026: prevent synthetic NCII and explosives content | **Conditional** — IT Rules 2026: prevent synthetic CSAM; report offences | **Not assessed** — Not stated separately | **Supports** — DPDP Act 2023 | **Not assessed** | **Conditional** — Growing | **Not assessed** — Not assessed for registration | **Avoid because of law** |
| UAE: DIFC / ADGM | Registration | **Not assessed** — Logging duty not stated | **Blocks** — FDL 34/2021 Art. 34 applies inside the free zones | **Conditional** — Terrorism, explosives and privacy offences fit refusals; TDRA content rules apply | **Conditional** — CSAM criminal; Child Digital Safety law requires platform filtering | **Blocks** — Broad state powers (UAE-wide finding) | **Supports** — DIFC DP Law 2020; ADGM DP Regs 2021 | **Not assessed** | **Conditional** — Growing (UAE-wide finding) | **Avoid** — 43/100, do not use as AI OpCo | **Avoid because of law (UAE-wide finding)** |
| UAE: Mainland | Both | **Not assessed** — Logging duty not stated | **Blocks** — FDL 34/2021 Art. 34 obscenity and public morals | **Conditional** — Terrorism, explosives and privacy offences fit refusals; TDRA content rules apply | **Conditional** — CSAM criminal; Child Digital Safety law requires platform filtering | **Blocks** — Broad state powers | **Supports** — PDPL 2021 | **Not assessed** | **Conditional** — Growing | **Avoid** — 31/100, hiring subsidiary only | **Avoid because of law** — 30/100 |

Criminal content is green in most of Europe, Switzerland, the BVI, the US, Japan, Iceland and Panama: terrorism, weapons and non-consensual intimate imagery are offences there, which fits the hard refusals, and no duty was found that forces a private AI chat provider to retain or scan conversations. It is amber in the UK, Canada, Australia, Brazil, Singapore, Malaysia, India and both UAE rows, where platform or intermediary duties on illegal, terrorist or harmful content exist or are proposed and may reach AI chat. The UK consultation on bringing chatbots into Online Safety Act duties closes on 26 January 2027, and Australia's designated internet services standard expects high-impact generative AI services to prevent pro-terror outputs.

CSAM is green across the EU and EEA, including Norway and Iceland, and in the BVI. Switzerland is amber because a broad provider reporting duty has been proposed but not adopted. It is amber where providers face reporting, detection, preservation or filtering duties: the US (report to NCMEC and keep reported material for one year), Canada, the UK, Australia, Brazil (keep detected content and user data for six months), Singapore, Malaysia, India, Panama (report on knowledge) and the UAE, and Japan (a best-efforts duty to prevent transmission). Some of these duties follow users wherever the servers sit; see [Laws that apply from any location](#everywhere).

<a id="usecases"></a>

## Product use cases by location

*Derived from the matrix: no stored history follows the data retention and government access cells; TEE inference follows GPU / TEE supply; uncensored but lawful models follows the criminal content and adult content cells; adult-neutral responses follow the obscenity cell.*

| Location | Private chat, no stored history | TEE (confidential) inference | Uncensored but lawful models | Adult-neutral responses |
| --- | --- | --- | --- | --- |
| Switzerland | Conditional | Limited supply | Supports | Supports |
| Finland | Partly assessed | Supports | Supports | Supports |
| Netherlands | Conditional | Supports | Supports | Supports |
| Sweden | Conditional | Supports | Supports | Supports |
| Norway | Partly assessed | Limited supply | Supports | Supports |
| Ireland | Partly assessed | Supports | Supports | Supports |
| British Virgin Islands | Partly assessed | No capacity | Conditional | Conditional |
| France | Conditional | Supports | Conditional | Conditional |
| Germany | Conditional | Supports | Conditional | Conditional |
| United Kingdom | Conditional | Supports | Conditional | Conditional |
| United States | At risk | Supports | Supports | Supports |
| Canada | Conditional | Supports | Conditional | Supports |
| Australia | Conditional | Limited supply | Conditional | Conditional |
| Japan | Partly assessed | Supports | Conditional | Conditional |
| Brazil | At risk | Limited supply | Conditional | Conditional |
| Iceland | Conditional | Supports | Blocks | Blocks |
| Panama | Conditional | Not assessed | Not assessed | Not assessed |
| Singapore | Conditional | Supports | Blocks | Blocks |
| Malaysia | Not assessed | Supports | Blocks | Blocks |
| India | At risk | Limited supply | Blocks | Blocks |
| UAE: DIFC / ADGM | At risk | Limited supply | Blocks | Blocks |
| UAE: Mainland | At risk | Limited supply | Blocks | Blocks |

"Uncensored but lawful models" combines the criminal content and adult content cells: it supports the use case when both fit, is conditional when either is conditional, and blocks when either blocks. It is grey where criminal content is grey, or where adult content was not assessed and neither cell is conditional or blocking. "Partly assessed" means one of the two underlying cells is favourable and the other was not assessed.

<a id="everywhere"></a>

## Laws that apply from any location

Choosing a registration or hosting location cannot remove duties that follow users, payments or app stores. These apply wherever PureSquare is registered or hosts.

### EU — AI Act Art. 50 transparency; GDPR; DSA Art. 6 and 8

Disclose AI interaction and label synthetic media for EU users. DSA Art. 8 forbids general monitoring obligations.

### UK — Online Safety Act 2023 and Crime and Policing Act 2026

s. 216A lets ministers bring generative AI chatbots into illegal-content duties; consultation closes 26 Jan 2027. Age-assurance duties where pornography is published.

### US — TAKE IT DOWN Act and state chatbot laws

Non-consensual intimate imagery, including AI deepfakes, is criminal; state laws such as CA SB 243 set self-harm and minors duties.

### Payments — Stripe, Recurly, Visa and Mastercard

Adult-content rules follow the product, not the merchant's country, so they apply equally to a BVI, Swiss or Dutch merchant.

### App stores — Apple Guideline 1.1.4 and Google Play

Overtly sexual or pornographic content is barred; adult-neutral modes are safer on the web than in native apps.

<a id="notes"></a>

## Notes and statutes by location

### Both — Switzerland


- Registration: SCC Art. 197 permits lawful adult content for those 16+ while banning CSAM, violence and bestiality. FADP in force Sept 2023, amended July 2025. The VÜPF surveillance ordinance revision is in a second consultation (Dec 2026); counsel to confirm whether a zero-retention AI chat app falls outside 'derived communication services'.
- Hosting: classed Usable. TEE supply is thinner and pricier than Finland or the Netherlands (unverified in detail), so it suits a premium sovereign tier.
- Data retention: the research gives Switzerland a no-logging score of 18/20 for hosting. Under the VÜPF (surveillance ordinance), retention falls on telecom providers and 'derived communication services' with extended duties: service and identification data for the relationship plus six months, and IP assignment data for six months. The VÜPF revision has moved to a second consultation. Counsel to confirm whether a zero-retention AI chat service is a derived communication service.
- Criminal content: SCC Art. 260ter covers criminal and terrorist organisations, and Art. 260sexies punishes recruiting, training and providing or obtaining instructions to make or use weapons, explosives or other dangerous substances with a view to a terrorist offence (Swiss Criminal Code, Fedlex; JuriUp, Art. 260sexies, in force 1 Nov 2026). Art. 197a punishes the unauthorised passing on of private sexual content, which covers non-consensual intimate imagery. These fit the hard refusals; no Swiss provider duty on terrorist or criminal content in private AI chat was found. SCC Art. 197, which bans CSAM, violence and bestiality, is an adult-content provision and is covered in the adult column.
- CSAM: on 11 Dec 2025 the Council of States adopted an amended motion 24.4020 asking for a general CSAM reporting duty on all intermediaries and technical service providers, including hosting and cloud providers, seated in or offering services in Switzerland, for suspected material they encounter; the National Council had to decide again. No adopted reporting duty was confirmed, so this is amber.

### Both — Finland


- Registration: Criminal Code Ch. 17 s. 18 restricts only depictions of children, violence and bestiality; 20% CIT; less recognisable consumer privacy brand than Switzerland.
- Hosting: flagship European GPU/TEE hubs (Nebius Mäntsälä, atNorth, Hetzner Helsinki), cheap green power, EU DSA Art. 6 and 8.
- Criminal content: terrorist content, explosives instructions and non-consensual intimate imagery are criminal across the EU (Directive (EU) 2017/541 on terrorism; national criminal codes). The Terrorist Content Online Regulation (EU) 2021/784 covers hosting services that store and disseminate information to the public; recital 14 excludes interpersonal communication services such as private messaging, and cloud infrastructure (EUR-Lex). DSA Art. 8 bars general monitoring duties. No EU duty was found that forces a private AI chat provider to retain or scan conversations, so the hard refusals fit.
- CSAM: the proposed EU CSAM Regulation was not adopted; the seventh negotiation round ended without agreement on 8 Dec 2026 and the file passes to Lithuania in January 2027. The interim ePrivacy derogation, revived by Regulation (EU) 2026/1881 until 3 Apr 2028, permits but does not require voluntary scanning by messaging and webmail providers and excludes E2EE. Parliament gave final approval to the revised child sexual abuse Directive on 15 Dec 2026: it adds offences, including AI systems designed to produce CSAM, but no provider scanning duties, with three years to implement. This fits CSAM as a hard refusal.

### Both — Netherlands


- Registration: Dutch Penal Code Art. 240/240b; full domestic EU AI Act and DSA jurisdiction; corporate tax 19–25.8%.
- Hosting: Wiv 2017 allows intelligence interception of cable traffic (Art. 48); no prompt-logging duty found.
- Criminal content: terrorist content, explosives instructions and non-consensual intimate imagery are criminal across the EU (Directive (EU) 2017/541 on terrorism; national criminal codes). The Terrorist Content Online Regulation (EU) 2021/784 covers hosting services that store and disseminate information to the public; recital 14 excludes interpersonal communication services such as private messaging, and cloud infrastructure (EUR-Lex). DSA Art. 8 bars general monitoring duties. No EU duty was found that forces a private AI chat provider to retain or scan conversations, so the hard refusals fit.
- CSAM: the proposed EU CSAM Regulation was not adopted; the seventh negotiation round ended without agreement on 8 Dec 2026 and the file passes to Lithuania in January 2027. The interim ePrivacy derogation, revived by Regulation (EU) 2026/1881 until 3 Apr 2028, permits but does not require voluntary scanning by messaging and webmail providers and excludes E2EE. Parliament gave final approval to the revised child sexual abuse Directive on 15 Dec 2026: it adds offences, including AI systems designed to produce CSAM, but no provider scanning duties, with three years to implement. This fits CSAM as a hard refusal.

### Hosting — Sweden


- Hosting: Swedish Penal Code Ch. 16 s. 10a/10b; Signals Intelligence Act (2008:717) allows collection of cable traffic crossing Sweden's borders. Slightly smaller hyperscale GPU/TEE catalogue than Finland.
- Criminal content: terrorist content, explosives instructions and non-consensual intimate imagery are criminal across the EU (Directive (EU) 2017/541 on terrorism; national criminal codes). The Terrorist Content Online Regulation (EU) 2021/784 covers hosting services that store and disseminate information to the public; recital 14 excludes interpersonal communication services such as private messaging, and cloud infrastructure (EUR-Lex). DSA Art. 8 bars general monitoring duties. No EU duty was found that forces a private AI chat provider to retain or scan conversations, so the hard refusals fit.
- CSAM: the proposed EU CSAM Regulation was not adopted; the seventh negotiation round ended without agreement on 8 Dec 2026 and the file passes to Lithuania in January 2027. The interim ePrivacy derogation, revived by Regulation (EU) 2026/1881 until 3 Apr 2028, permits but does not require voluntary scanning by messaging and webmail providers and excludes E2EE. Parliament gave final approval to the revised child sexual abuse Directive on 15 Dec 2026: it adds offences, including AI systems designed to produce CSAM, but no provider scanning duties, with three years to implement. This fits CSAM as a hard refusal.

### Hosting — Norway


- Hosting: Penal Code 2005 s. 317 defines criminal pornography as sexual depictions that are offensive or degrading, including violence, animals and corpses; ordinary adult content is not covered. EEA member of the Nine Eyes intelligence grouping, noted for context only.
- Criminal content and CSAM: s. 317 covers sexual depictions that are offensive or degrading, including violence; no Norwegian duty was found that forces a private AI chat provider to retain or scan conversations for criminal content or CSAM. Whether the EU CSAM rules apply in Norway through the EEA was not checked.

### Hosting — Ireland


- Hosting: adult pornography lawful; child material criminal (1998 Act s. 5). The government agreed in July 2026 to draft a ban on extreme or violent pornography, worth watching because such material is already a hard refusal.
- Criminal content: terrorist content, explosives instructions and non-consensual intimate imagery are criminal across the EU (Directive (EU) 2017/541 on terrorism; national criminal codes). The Terrorist Content Online Regulation (EU) 2021/784 covers hosting services that store and disseminate information to the public; recital 14 excludes interpersonal communication services such as private messaging, and cloud infrastructure (EUR-Lex). DSA Art. 8 bars general monitoring duties. No EU duty was found that forces a private AI chat provider to retain or scan conversations, so the hard refusals fit.
- CSAM: the proposed EU CSAM Regulation was not adopted; the seventh negotiation round ended without agreement on 8 Dec 2026 and the file passes to Lithuania in January 2027. The interim ePrivacy derogation, revived by Regulation (EU) 2026/1881 until 3 Apr 2028, permits but does not require voluntary scanning by messaging and webmail providers and excludes E2EE. Parliament gave final approval to the revised child sexual abuse Directive on 15 Dec 2026: it adds offences, including AI systems designed to produce CSAM, but no provider scanning duties, with three years to implement. This fits CSAM as a hard refusal.

### Both — British Virgin Islands


- Registration, revised view (22 Dec 2026): with working Stripe, Recurly and app store accounts already held by the BVI entity, payment onboarding is largely solved, and BVI rises from 68 to 76/100. It is a reasonable operating and contracting option to explore. The remaining gap is content-law clarity (s. 284), no EU adequacy, offshore reputation and the EU tax Annex II listing, not payments.
- Content law: Criminal Code 1997 s. 284 makes it an offence (up to six months or a $500 fine) to make, produce or possess obscene matter 'tending to corrupt morals' for trade, distribution or public exhibition, to put it into circulation, to carry on a business concerned with it, or to advertise it. Whether a private chatbot reply counts as distribution or public exhibition is untested.
- Privacy: DPA 2021 s. 7(1)(c) restricts transfers abroad unless there is proof of adequate safeguards or consent; the regulations defining adequacy are still pending. GDPR Art. 3(2) and Art. 27 apply to a BVI controller serving EU users.
- Hosting: classed 'Avoid for practical reasons'. No meaningful GPU or confidential-computing capacity found; the BVI internet exchange is about 27 Gbps. Logging and government access were not assessed for hosting.
- CSAM: Computer Misuse and Cybercrime Act 2014 s. 14 makes it an offence to produce child pornography for publication through a computer, to publish it through a computer, or to possess it on a computer or storage medium (up to 14 years or $250,000). No reporting, scanning or retention duty for providers was found in that Act.
- Criminal content: the Counter-Terrorism Act 2021 (No. 33 of 2021) s. 29 makes it an offence to distribute, circulate or electronically transmit a terrorist publication intending, or reckless as to, encouragement of or assistance in terrorism; s. 17 covers providing instruction or training for terrorist acts. The Computer Misuse and Cybercrime (Amendment) Act 2019 inserted s. 14H, which makes it an offence to capture, publish or transmit an image of a private area of another person without consent. These fit the hard refusals, and no BVI duty was found that forces a provider to retain or scan conversations for criminal content.

### Hosting — France


- Hosting: Penal Code Art. 227-24 (as amended 2021) penalises pornographic messages that minors may see; the SREN law of 21 May 2024 requires age checks on pornographic sites. Intelligence Act 2015 allows algorithmic analysis of connection data on operator networks.
- Criminal content: terrorist content, explosives instructions and non-consensual intimate imagery are criminal across the EU (Directive (EU) 2017/541 on terrorism; national criminal codes). The Terrorist Content Online Regulation (EU) 2021/784 covers hosting services that store and disseminate information to the public; recital 14 excludes interpersonal communication services such as private messaging, and cloud infrastructure (EUR-Lex). DSA Art. 8 bars general monitoring duties. No EU duty was found that forces a private AI chat provider to retain or scan conversations, so the hard refusals fit.
- CSAM: the proposed EU CSAM Regulation was not adopted; the seventh negotiation round ended without agreement on 8 Dec 2026 and the file passes to Lithuania in January 2027. The interim ePrivacy derogation, revived by Regulation (EU) 2026/1881 until 3 Apr 2028, permits but does not require voluntary scanning by messaging and webmail providers and excludes E2EE. Parliament gave final approval to the revised child sexual abuse Directive on 15 Dec 2026: it adds offences, including AI systems designed to produce CSAM, but no provider scanning duties, with three years to implement. This fits CSAM as a hard refusal.

### Hosting — Germany


- Hosting: StGB s. 184 bars offering adult content to under-18s and youth-media rules (JMStV) require closed user groups with age verification. The Bundestag passed an IP-address retention law on 18 Dec 2026; details and entry into force are to be confirmed.
- Criminal content: terrorist content, explosives instructions and non-consensual intimate imagery are criminal across the EU (Directive (EU) 2017/541 on terrorism; national criminal codes). The Terrorist Content Online Regulation (EU) 2021/784 covers hosting services that store and disseminate information to the public; recital 14 excludes interpersonal communication services such as private messaging, and cloud infrastructure (EUR-Lex). DSA Art. 8 bars general monitoring duties. No EU duty was found that forces a private AI chat provider to retain or scan conversations, so the hard refusals fit.
- CSAM: the proposed EU CSAM Regulation was not adopted; the seventh negotiation round ended without agreement on 8 Dec 2026 and the file passes to Lithuania in January 2027. The interim ePrivacy derogation, revived by Regulation (EU) 2026/1881 until 3 Apr 2028, permits but does not require voluntary scanning by messaging and webmail providers and excludes E2EE. Parliament gave final approval to the revised child sexual abuse Directive on 15 Dec 2026: it adds offences, including AI systems designed to produce CSAM, but no provider scanning duties, with three years to implement. This fits CSAM as a hard refusal.

### Hosting — United Kingdom


- Hosting: Online Safety Act Part 5 requires highly effective age assurance where pornography is published (from 2025). The Crime and Policing Act 2026 made pornography depicting strangulation, incest and under-16s illegal from 6 Nov 2026. The consultation on bringing generative AI chatbots into OSA illegal-content duties closes 26 Jan 2027.
- Access: Investigatory Powers Act 2016 allows retention and technical capability notices, with extraterritorial enforcement added by the 2024 amendment.
- Criminal content: terrorist content, non-consensual intimate images and CSAM are priority illegal content under the Online Safety Act. The government consultation of 8 Dec 2026 (closing 26 Jan 2027) proposes a new OSA category for standalone AI chatbots, with duties to assess and proportionately mitigate the risk that users generate illegal content or use the service to facilitate priority offences; Ofcom would set measures in Codes of Practice. It is minded to carry over supporting duties, including reporting CSEA content to the NCA, content reporting and record-keeping. Consultation only, so amber.
- CSAM: the OSA duty to report CSEA content applies to regulated user-to-user services from 7 Apr 2026 (Ofcom); whether a standalone private chatbot is in scope today is the gap the consultation addresses.

### Hosting — United States


- Hosting: deepest and cheapest H100/H200/B200 TEE supply (Phala, NEAR, CoreWeave), but the CLOUD Act and FISA s. 702 weaken the 'Private AI' narrative. US providers must report apparent CSAM to NCMEC (18 U.S.C. s. 2258A). State laws such as CA SB 243 impose self-harm and minors duties on chatbots; these follow users.
- Data retention: there is no general federal mandate to retain content. Under the ECPA a government entity may require a provider to preserve records and evidence in its possession for up to 180 days pending legal process, and a court order or subpoena may require a back-up copy of communications to be preserved; telecom carriers keep billing records (ICLG, USA 2027).
- Criminal content: the TAKE IT DOWN Act criminalises non-consensual intimate imagery, including AI deepfakes, which matches a hard refusal; no federal duty to monitor private chats for criminal content was found.
- CSAM: 18 U.S.C. s. 2258A requires providers to report apparent CSAM to NCMEC once they have actual knowledge; s. 2258A(f) imposes no duty to monitor; s. 2258A(h) requires reported material to be preserved for one year. Reporting on knowledge fits in-memory checks, but preserving reported material is retention, so amber.

### Hosting — Canada


- Hosting: obscenity (Criminal Code s. 163) is judged by harm under R v Butler (1992); consensual non-violent adult content is generally lawful. The condition is intelligence and lawful-access exposure.
- Data retention and access: Bill C-22, the Lawful Access Act, received Royal Assent on 16 Dec 2026. Regulations may require designated core providers to build technical access capabilities and keep metadata for up to six months; content and browsing history are excluded, and providers are not required to break E2EE they cannot decrypt. Whether a private AI chat provider would be designated is unconfirmed.
- CSAM: the Mandatory Reporting Act requires internet service providers to notify police and preserve data for 21 days. Bill C-16 (Royal Assent 18 Jun 2026) widens this to hosting and interpersonal communication services and extends preservation to one year; the duty applies where the computer system is in Canada, the provider controls it and the material is stored on it. Sections 178 to 183 take effect on a day set by order in council; commencement was not confirmed.
- Criminal content: terrorism offences and non-consensual distribution of intimate images are criminal under the Criminal Code, which fits the hard refusals; the condition is C-22.

### Hosting — Australia


- Hosting: Age-Restricted Material Codes in force from 27 Dec 2025; generative AI services capable of producing age-restricted material face age-assurance duties. Assistance and Access Act 2018 powers were not re-verified this round.
- Criminal content and CSAM: the Online Safety (Designated Internet Services—Class 1A and Class 1B Material) Industry Standard 2024 applies to services used by Australian users wherever the provider is. A generative AI service able to produce high-impact material is a 'high impact generative AI DIS' unless its controls make that risk immaterial (s. 6 definitions). Such services must detect known child sexual exploitation material, prevent CSAM and pro-terror outputs, remove them unless an authority requires them to be kept, and notify. Section 38 requires all designated internet services to keep records of compliance actions for at least two years after the end of the calendar year. Detection duties do not require measures that would make end-to-end encryption less effective. An adult-neutral service could fall in scope, so amber. Class 1A covers CSAM and pro-terror material; non-consensual intimate imagery is also criminal (Criminal Code Amendment (Deepfake Sexual Material) Act 2024).

### Hosting — Japan


- Hosting: Penal Code Art. 175 (1907, amended 2011) criminalises distributing obscene material, including by telecommunications; courts treat explicit uncensored sexual material as obscene.
- Criminal content: the Act on Punishment of Preparation of Acts of Terrorism and Other Organized Crimes covers preparation of terrorism by organised groups (Ministry of Justice), and the 2014 Act on prevention of damage from provision of private sexual image records covers revenge porn. These fit the hard refusals. Telecom content retention is generally not allowed under the Telecommunications Business Act (ICLG, Japan 2027).
- CSAM: the Act on Punishment of Activities Relating to Child Prostitution and Child Pornography, and the Protection of Children (Act No. 52 of 1999) Art. 16-3 asks businesses that provide telecommunications services needed to send information to unspecified persons over the internet, or to view it, to endeavour to cooperate with investigators, to take measures within their control to prevent the transmission of child pornography, and to take other preventive measures (e-Gov law data). It is a best-efforts duty with no reporting or retention period, but whether a private AI chat service is such a business is unclear, so this is amber.

### Hosting — Brazil


- Hosting: Penal Code Art. 234 criminalises making or keeping obscene material for trade, distribution or public exhibition; enforcement against online adult content appears limited (unverified). Marco Civil da Internet platform-liability rules changed after the Supreme Court ruling on Art. 19 (2025).
- Data retention: under the Marco Civil da Internet (Law 12.965/2014), internet application providers must keep records of access to applications, under confidentiality, for six months; connection providers keep connection records for one year. Disclosure of access logs or content needs a court order (ICLG, Brazil 2027). Six-month access records conflict with a no-history promise, so this cell is red.
- Criminal content: Decree 12.975/2026 amended Decree 8.771/2016 and set duties of care, transparency and risk prevention for internet application providers, overseen by the ANPD; whether these reach a private AI chat service was not confirmed.
- CSAM: Law 15.211/2025 (Child and Adolescent Digital Statute) Art. 27 requires IT product and service providers available in Brazil to remove and report apparent child sexual abuse content detected in their services to competent authorities, and to keep, for the Marco Civil Art. 15 period (six months), the content generated, uploaded or shared by any user named in the report, related metadata, and the user's data.

### Both — Iceland


- Registration: Penal Code Art. 210 still technically criminalises producing or distributing adult pornography (up to 6 months' prison). Small banking ecosystem and not directly Stripe-supported. Scored 53/100.
- Hosting: scored 68/100 with verdict 'Watch Art. 210 risk', but the later data centre list classes Iceland 'Avoid because of law'. Enforcement practice is unverified. Excellent renewable GPU capacity (Verne Global, atNorth).
- Data retention: the Electronic Communications Act No. 70/2022 prohibits processing electronic communication data unless consented to or authorised by law, but telecommunications companies must keep a minimum record of users' telecommunications for six months for criminal investigations and public safety (DLA Piper). Whether an AI chat provider counts as a telecommunications company was not confirmed.
- Criminal content and CSAM: no Icelandic duty was found that forces a private AI chat provider to retain or scan conversations. Iceland is already 'avoid because of law' on adult content.

### Registration — Panama


- Registration: removed from the EU tax blacklist Annex I on 9 Oct 2026, and light data protection, but unsupported by Stripe, lacks EU adequacy, faces banking and payment scrutiny and offers weaker trust for a privacy brand. Scored 56/100, 'Not recommended'.
- Hosting: Panama was excluded from hosting because of the absence of hyperscale or confidential GPU infrastructure; it was not assessed.
- Data retention: Law 51 of 2009 sets rules for retaining, protecting and handing over telephone and internet users' data for criminal investigations, covering origin, recipient, time, type, device and location of communications; obliged parties are usually telecommunication service providers (Necessary and Proportionate, 2020). The retention period and whether an AI service is covered were not confirmed.
- Criminal content: Penal Code Art. 293 criminalises terrorism, including acts using weapons, explosives or cyber operations (Countering Terrorism Worldwide, Panama); Art. 166-A criminalises disseminating, producing or trading intimate, sexual or nude content of a person without consent, including simulated content, by information technology or other means (vLex, Código Penal). These fit the hard refusals, and no Panama duty was found that forces a provider to retain or scan conversations for criminal content.
- CSAM: Penal Code Arts. 184 and 185 criminalise producing, distributing or possessing child sexual abuse material, real or simulated. Art. 189 punishes, with one to three years' prison, anyone who knows of the use of minors in offences in that chapter, whether through their office, business or profession or any other source, and fails to report it (ICMEC, Panama National Child Protection Legislation, Sept 2022). NCMEC's March 2024 summary says online platforms are not required to detect, report or remove CSAM. Reporting on knowledge fits in-memory checks, but Art. 189 is a criminal-law duty on anyone with knowledge, so this is amber. Ley 22 of 2007 requires internet cafés to block minors' access to pornographic sites and ISPs to offer parental controls; it sets no CSAM duty.

### Both — Singapore


- Registration: tier-1 banking, Stripe support and 17% CIT, but Penal Code s. 292 and the 2025/2026 amendments punish large-scale electronic circulation of obscene material (up to 2 years' prison).
- Hosting: strong APAC GPU connectivity; broad investigation powers.
- Data retention: telecom licences may require records such as IP address and port assignments, timestamps and call detail records, typically for 12 calendar months (ICLG, Singapore 2027). Whether an AI chat provider needs such a licence was not confirmed.
- Criminal content: under the Online Criminal Harms Act 2023 the government can issue directions to any online service provider where there is reasonable suspicion of online activity linked to an offence. Making, distributing and possessing voyeuristic or intimate images without consent has been criminal since 2019 (The Straits Times, June 2026).
- CSAM: IMDA's Code of Practice for Online Safety requires designated social media services to detect and remove egregious content such as child pornography and terrorism proactively. Whether a private AI chat service could be designated was not confirmed.

### Hosting — Malaysia


- Hosting: Penal Code s. 292 criminalises distributing obscene material; Communications and Multimedia Act 1998 s. 211 covers obscene or indecent online content. Logging, monitoring and government access not assessed in detail.
- Criminal content and CSAM: the Online Safety Act 2025 (Act 866) came into force on 1 Jan 2026 and applies to licensed service providers, with extraterritorial reach; internet messaging and social media providers with eight million or more Malaysian users are deemed licensed. 'Harmful content' includes CSAM, terrorism or violence and indecent content; CSAM and financial fraud are priority harmful content. Private messaging features are excluded (RDS Law Partners, April 2026). In January 2026 MCMC said platforms must take preventive measures against harmful content, including obscene material, and urged safeguards for AI features and chatbots (Malay Mail, 3 Jan 2026). Because 'indecent' content is covered and chatbots are named, criminal content is amber. Data retention: the PDPA sets no fixed period; no logging mandate was verified.

### Hosting — India


- Hosting: IT Act 2000 s. 67 and s. 67A criminalise publishing or transmitting obscene or sexually explicit material electronically. CERT-In directions of April 2022 require data centres, service providers and VPN providers to keep logs, and VPN providers to keep customer records, for 180 days.
- Criminal content and CSAM: the IT (Intermediary Guidelines) Amendment Rules 2026, in force 20 Feb 2026, require intermediaries that enable creation of synthetically generated information to deploy technical measures, including automated tools, to prevent synthetic content containing child sexual exploitative material or non-consensual intimate imagery, or relating to preparation or procurement of explosives or arms (Rule 3(3)). Intermediaries must tell users every three months that content amounting to an offence, including under POCSO, will be reported to authorities (Rule 3(1)(c)). Automated prevention fits in-memory checks, but the reporting expectation and 180-day logs make this amber (Argus Partners, Feb 2026).

### Registration — UAE: DIFC / ADGM


- Registration: common-law commercial courts and strong data regimes, but Federal Law No. 8 of 2004 confirms UAE federal criminal law, including FDL 34/2021 Art. 34 on obscene material and public morals, applies inside DIFC and ADGM. The Child Digital Safety FDL is cited but its duties are not described.
- Hosting: assessed for the UAE as a whole, 'Avoid because of law'.
- Criminal content: Federal Decree-Law 34 of 2021 criminalises advocating terrorist groups or disseminating methods of manufacturing incendiary devices, weapons and explosives (Art. 21), promoting firearms, ammunition or explosives (Art. 29), and invading privacy (Art. 44), which covers non-consensual intimate imagery. These offences fit the hard refusals, but no UAE rule was found that separates private AI chat from public content, and TDRA content rules apply.
- CSAM: FDL 34/2021 Arts. 35 and 36 criminalise engaging children in pornography and possessing child pornographic material. The Child Digital Safety Federal Decree-Law 26 of 2025 (in force 1 Jan 2026) applies to internet service providers and digital platforms, including smart applications, operating in or targeting users in the UAE; platforms must provide age verification, age-restriction tools and blocking, filtering and age-rating tools for content, and a reporting mechanism for harmful content is regulated.
- Data retention: no UAE retention rule for AI or online service providers was verified, so the cell stays grey.

### Both — UAE: Mainland


- Registration: direct exposure to strict criminal obscenity, public-morals and media laws (FDL 34/2021, FDL 55/2023). Keep the existing UAE entity strictly as a ring-fenced local hiring and services subsidiary with no customer contracts, IP or servers.
- Hosting: FDL 34/2021 Art. 34 and TDRA content filtering rules. Never host adult-neutral inference servers in the UAE.
- Staff risk: UAE-resident engineers or executives who manage a service generating obscene content could face personal risk under Art. 34 unless strictly ring-fenced; a question for UAE counsel.
- Criminal content: Federal Decree-Law 34 of 2021 criminalises advocating terrorist groups or disseminating methods of manufacturing incendiary devices, weapons and explosives (Art. 21), promoting firearms, ammunition or explosives (Art. 29), and invading privacy (Art. 44), which covers non-consensual intimate imagery. These offences fit the hard refusals, but no UAE rule was found that separates private AI chat from public content, and TDRA content rules apply.
- CSAM: FDL 34/2021 Arts. 35 and 36 criminalise engaging children in pornography and possessing child pornographic material. The Child Digital Safety Federal Decree-Law 26 of 2025 (in force 1 Jan 2026) applies to internet service providers and digital platforms, including smart applications, operating in or targeting users in the UAE; platforms must provide age verification, age-restriction tools and blocking, filtering and age-rating tools for content, and a reporting mechanism for harmful content is regulated.
- Data retention: no UAE retention rule for AI or online service providers was verified, so the cell stays grey.

<a id="sources"></a>

## Sources for the newly filled cells

Public sources behind the criminal content, CSAM and data retention cells filled on 22 December 2026, grouped by location. The earlier comparison Page lists the sources for the other cells.

1. [Swiss Criminal Code (SR 311.0): Arts. 197, 197a, 260ter and 260sexies](https://www.fedlex.admin.ch/eli/cc/54/757_781_799/en) (Fedlex)
2. [Art. 260sexies: recruiting, training and instructions for a terrorist act](https://juriup.ch/lois/cp/art-260sexies/) (JuriUp)
3. [VÜPF: ordinance on the surveillance of post and telecommunications](https://www.fedlex.admin.ch/eli/cc/2018/32/de) (Fedlex)
4. [Council of States backs a broad CSAM reporting duty (motion 24.4020, 11 Dec 2025)](https://www.parlament.ch/de/services/news/Seiten/2025/20251211115351735194158159026_bsd070.aspx) (Swiss Parliament)
5. [Regulation (EU) 2021/784 on terrorist content online](https://eur-lex.europa.eu/legal-content/EN/ALL/?uri=celex:32021R0784) (EUR-Lex)
6. [Directive (EU) 2017/541 on combating terrorism](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32017L0541) (EUR-Lex)
7. [Regulation (EU) 2026/1881 extending the ePrivacy derogation for CSAM detection](https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=OJ:L_202601881) (EUR-Lex)
8. [European Parliament approves new law to combat child sexual abuse (15 Dec 2026)](https://www.europarl.europa.eu/news/en/press-room/20261210IPR49331/european-parliament-approves-new-law-to-combat-child-sexual-abuse) (European Parliament)
9. [CSAR: a year in review (EU CSAM Regulation negotiations)](https://cdt.org/insights/csar-a-year-in-review-what-happened-and-what-comes-next/) (Center for Democracy and Technology)
10. [Computer Misuse and Cybercrime (Amendment) Act 2019, s. 14H violation of privacy](https://laws.gov.vg/sites/default/files/2024-04/Act%20No%209%20of%202019-Computer%20Misuse%20and%20Cybercrime%20%28Amendment%29%20Act%2C%202019.pdf) (BVI Laws)
11. [Counter-Terrorism Act 2021, ss. 17 and 29](https://www.bvifsc.vg/sites/default/files/counter-terrorism_act_2021.pdf) (BVI Financial Services Commission)
12. [AI chatbots: closing gaps in the Online Safety Act's illegal content duties (8 Dec 2026)](https://www.gov.uk/government/consultations/ai-chatbots-closing-gaps-and-updating-the-online-safety-acts-illegal-content-duties) (GOV.UK)
13. [Duty to report CSEA content: know the rules and how to comply](https://www.ofcom.org.uk/online-safety/illegal-and-harmful-content/duty-to-report-child-sexual-exploitation-and-abuse-csea-content-know-the-rules-and-how-to-comply) (Ofcom)
14. [18 U.S.C. s. 2258A: reporting requirements of providers](https://uscode.house.gov/us/usc/t18/s2258A/) (Office of the Law Revision Counsel)
15. [USA: Telecoms, Media and Internet Laws and Regulations 2027](https://iclg.com/practice-areas/telecoms-media-and-internet-laws-and-regulations/usa) (ICLG)
16. [Lawful access legislation (Bill C-22) receives Royal Assent (16 Dec 2026)](https://www.canada.ca/en/public-safety-canada/news/2026/12/lawful-access-legislation-to-keep-canadians-safe-receives-royal-assent.html) (Public Safety Canada)
17. [Bill C-16, Protecting Victims Act: Royal Assent](https://www.parl.ca/DocumentViewer/en/14204951) (Parliament of Canada)
18. [Bill C-16 and Canada's CSAM reporting regime](https://www.osler.com/en/insights/updates/bill-c-16-federal-child-sexual-abuse-exploitation-material-reporting-regime/) (Osler)
19. [Online Safety (Designated Internet Services—Class 1A and Class 1B Material) Industry Standard 2024](https://www.legislation.gov.au/F2024L00710/asmade) (Federal Register of Legislation)
20. [Act on Punishment of Activities Relating to Child Prostitution and Child Pornography (Act No. 52 of 1999), Art. 16-3](https://laws.e-gov.go.jp/api/1/lawdata/411AC0100000052) (e-Gov law data)
21. [Japan: Telecoms, Media and Internet Laws and Regulations 2027](https://iclg.com/practice-areas/telecoms-media-and-internet-laws-and-regulations/japan/) (ICLG)
22. [Brazil: Telecoms, Media and Internet Laws and Regulations 2027 (Marco Civil Art. 15)](https://iclg.com/practice-areas/telecoms-media-and-internet-laws-and-regulations/brazil) (ICLG)
23. [Lei No. 15.211/2025 (Estatuto Digital da Criança e do Adolescente), Art. 27](http://legislacao.planalto.gov.br/legisla/legislacao.nsf/Viw_Identificacao/lei%2015.211-2025?OpenDocument) (Planalto)
24. [Decreto No. 12.975/2026 (duties for internet application providers)](https://www.gov.br/anpd/pt-br/centrais-de-conteudo/outros-documentos-e-publicacoes-institucionais/decreto-12-975-ingles.pdf) (ANPD)
25. [Online privacy in Iceland (Electronic Communications Act No. 70/2022)](https://www.dlapiperdataprotection.com/?t=collection-and-processing&c=IS) (DLA Piper)
26. [The state of communication and privacy law in Panama (2020), Law 51 of 2009](https://necessaryandproportionate.org/country-reports/panama/twenty-twenty/) (Necessary and Proportionate)
27. [Código Penal de Panamá: Arts. 166-A, 184, 185 and 189](https://vlex.com.pa/vid/codigo-penal-40514303) (vLex)
28. [Panama: National Child Protection Legislation (Sept 2022), Art. 189 reporting duty](https://cdn.icmec.org/wp-content/uploads/2022/09/ICMEC-Panama-National-Legislation-Sep-2022.pdf) (ICMEC)
29. [Panama legal research (March 2024): platform duties on CSAM](https://www.missingkids.org/content/gpp-ncmec/us/en/legal-summaries/panama.html) (NCMEC)
30. [Counterterrorism laws in Panama: Penal Code Art. 293](https://counterterrorlaw.info/country/panama) (Countering Terrorism Worldwide)
31. [Singapore: Telecoms, Media and Internet Laws and Regulations 2027](https://iclg.com/practice-areas/telecoms-media-and-internet-laws-and-regulations/singapore/) (ICLG)
32. [Online Criminal Harms Act 2023](https://sso.agc.gov.sg/Act/OCHA2023) (Singapore Statutes Online)
33. [Online Safety Act 2025 (Act 866)](https://www.mcmc.gov.my/skmmgovmy/media/Media-Files/ONSA-Doc/Online-Safety-Act-2025-Act-866-1.pdf) (MCMC)
34. [MCMC to summon X over alleged misuse of AI for harmful content (3 Jan 2026)](https://www.malaymail.com/news/malaysia/2026/01/03/mcmc-to-summon-x-over-alleged-misuse-of-ai-for-harmful-content/204184) (Malay Mail)
35. [Overview of the IT (Intermediary Guidelines) Amendment Rules 2026 (20 Feb 2026)](https://www.argus-p.com/updates/updates/update-overview-of-the-it-intermediary-amendment-rules-2026) (Argus Partners)
36. [Federal Decree-Law No. 34 of 2021 on countering rumours and cybercrimes](https://polaris.ae/en/legislation/federal-decree-law-34-2021/text/) (Polaris Legal Library)
37. [Federal Decree by Law regarding Child Digital Safety (No. 26 of 2025)](https://uaelegislation.gov.ae/en/legislations/3912) (UAE Legislation)

- BVI: Computer Misuse and Cybercrime Act 2014 s. 14 (child pornography), from the Act text checked for this chart.
- Malaysia: RDS Law Partners, 'From Platform Discretion To Statutory Oversight: Malaysia's Online Safety Act 2025' (April 2026).
- Singapore: The Straits Times, 'OSRA, OCHA, POHA: The alphabet soup that governs Singapore's online space' (June 2026); IMDA Code of Practice for Online Safety.
- Japan: Act on Punishment of Preparation of Acts of Terrorism and Other Organized Crimes, and the 2014 Act on prevention of damage from provision of private sexual image records, as cited in the Japan notes.

<a id="gaps"></a>

## Gaps and inconsistencies in the source

- BVI: the executive summary, the registration table (68/100, 'Keep as Holding Parent') and combination 4 (74/100) of the comparison Page still say BVI is unsuitable as a merchant because of payments. The later BVI reassessment raises BVI to 76/100 as a reasonable operating option because the BVI entity already holds Stripe, Recurly and app store accounts. This chart uses the revised view.
- BVI hosting: the data centre list classes BVI / Caribbean 'Avoid for practical reasons' (no GPU capacity) but shows its class in the warning colour used for 'usable with conditions'. This chart shows it as conditional, with the reason in the cell.
- Iceland hosting: scored 68/100 with verdict 'Watch Art. 210 risk' in the hosting comparison, but classed 'Avoid because of law' in the later data centre list. This chart uses the later class.
- Count: the comparison Page says '10 jurisdictions assessed (9 registration + 8 hosting)', but the data centre list covers 20 regions.
- TAKE IT DOWN Act: the extraterritorial table says it was signed May 2026, while the data centre sources say 19 May 2025.
- UAE: registration was assessed separately for DIFC / ADGM and the mainland, but hosting only for the UAE as a whole, so both UAE rows carry the same hosting findings.
- Still grey (not assessed): Panama adult content; data retention for Malaysia and both UAE rows; government access for Finland, Norway, Ireland, the BVI, Germany, Japan, Brazil, Panama, Malaysia and India; age assurance everywhere except France, Germany, the UK and Australia; registration verdicts for locations assessed only for hosting; and Panama's GPU supply and hosting verdict, because Panama was excluded from hosting.
- Possible effect on an earlier verdict, Brazil: the Marco Civil (Law 12.965/2014) requires internet application providers to keep access records for six months, and Law 15.211/2025 Art. 27 requires providers to keep detected CSAM content, metadata and the user's data for six months. Together these point towards 'avoid because of law' rather than 'usable with conditions', pending counsel confirming whether a private AI chat service is an internet application provider. The verdict is unchanged.
- Possible effect on an earlier verdict, Canada: the Lawful Access Act (Bill C-22) may require designated core providers to keep metadata for up to six months, and Bill C-16 widens CSAM reporting and extends preservation to one year once in force. These support keeping Canada 'usable with conditions'. The verdict is unchanged.
- Possible effect on an earlier verdict, Australia: the designated internet services standard requires high-impact generative AI services to detect known CSAM and prevent CSAM and pro-terror outputs, and s. 38 requires compliance records to be kept for two years. It applies to services used by Australian users wherever the provider's servers sit. This supports keeping Australia 'usable with conditions'. The verdict is unchanged.

---

See also: [Hosting strategy](03-hosting-strategy.md), [Legal risks](06-legal-risks.md).
