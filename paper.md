# Agents can pay with cards. What about everything else?

**Agentic payments and local payment methods: what PSPs and merchants should build next**

*Mohit Chandna · December 2026 · Europe & Middle East focus*

> **How to read this.** Claims are tagged **[Fact]** (from a primary or well-sourced public document, linked in [Sources](#sources)), **[Inference]** (my reasoning from facts) or **[Assumption]** (my view, worth testing). The agentic payments market moves monthly. Check the dates.

---

## TL;DR

1. **The agent payment rails are being built around cards.** Visa, Mastercard, Stripe/OpenAI and Google have all shipped ways for AI agents to pay. Their most mature path today is a **tokenised card** with spending limits.
2. **Much of Europe and the Middle East doesn't pay that way.** Bank transfers, wallets, BNPL and direct debit carry a large share of e-commerce. Most of them ask the shopper to approve each payment in a bank or wallet app, and **that step breaks when an agent pays alone**.
3. **The fix is permission in advance, not approval every time.** Mandates, variable recurring payments and stored wallet tokens let a shopper say once: *"this agent may spend up to €200 on groceries for 30 days."* The PSPs and payment platforms that make local methods work this way first will shape how agents pay in these markets.

---

## 1. What changed in 2025–26

In eighteen months, "AI agents that buy things" moved from demos to live payments. The main building blocks:

| Initiative | Who | What it does | Payment methods today |
|---|---|---|---|
| **Visa Intelligent Commerce** | Visa | APIs and tokenised "AI-ready" card credentials. Shoppers set spending limits and conditions for agents. Announced April 2025 **[Fact]** | Visa cards |
| **Trusted Agent Protocol** | Visa, with Cloudflare | Lets merchants recognise trusted agents and tell them apart from bots, using agent signatures. Announced October 2025 **[Fact]** | Rail-neutral (identity layer) |
| **Mastercard Agent Pay** | Mastercard | "Agentic tokens" built on Mastercard's existing tokenisation. Launched April 2025 **[Fact]**; current rollout scope **to verify** | Mastercard cards |
| **Agentic Commerce Protocol (ACP)** | OpenAI and Stripe | Standard for checkout inside AI assistants. Stripe's Shared Payment Token lets an agent pass a limited, expiring reference to a payment method **[Fact]** | Cards, wallets (Apple Pay, Google Pay, Link), with BNPL (Klarna, Affirm) being added; availability varies by country **[Fact]** |
| **Agent Payments Protocol (AP2)** | Google and partners | Signed "mandates" that prove what the shopper approved, for both shopper-present and shopper-absent purchases. Announced September 2025 **[Fact]** | Designed to be rail-agnostic. Cards first; real-time bank transfers are on the roadmap **[Fact]** |
| **Universal Commerce Protocol (UCP)** | Google with large retailers | Product discovery and checkout for agents. Reported launch January 2026 **[to verify]** | Leaves payment to the handler |
| **Machine payments (MPP, x402)** | Stripe and partners; Coinbase | Machine-to-machine payments over HTTP, for APIs and digital goods **[Fact]** | Cards and stablecoins |

**The pattern [Inference]:** the identity and checkout layers are rail-neutral, but the **payment layer that works today is mostly cards**, because card networks already had tokenisation, spending controls and dispute rules to extend.

---

## 2. Why local payment methods are harder

Local payment methods were designed around a human approving each payment. That works well for fraud and consent, and it's exactly what an autonomous agent can't do.

The grid below shows how each family of methods handles two situations:
- **Shopper present:** the agent prepares the purchase, and the shopper approves it in the moment.
- **Agent alone:** the agent completes the purchase later, within rules the shopper set earlier.

| Method family | Examples (Europe / Middle East) | How the shopper approves today | Shopper present | Agent alone |
|---|---|---|---|---|
| Bank redirect / pay-by-bank | iDEAL-style redirects, open-banking payments | Logs in to their bank and approves each payment | ✅ Works: the agent hands over a link or deep link | ❌ **Breaks:** needs a fresh bank approval every time |
| Wallet with in-app approval | Wero, national wallets | Approves a push notification in the wallet app | ✅ Works | ⚠️ **Needs a mandate** or a stored token the wallet supports |
| QR-based | QR wallet and instant-payment schemes | Scans and approves | ✅ Works, if the shopper is at a screen | ❌ **Breaks** |
| BNPL | Klarna-style; Tabby, Tamara in the GCC | Credit check and plan acceptance | ✅ Works | ⚠️ **Partly:** some providers now support agent tokens [Fact]; credit decisions on behalf of a shopper raise consumer-credit questions [Inference] |
| Direct debit / recurring mandates | SEPA Direct Debit, UK variable recurring payments | Signs a mandate once | ✅ Works | ✅ **Best fit:** the mandate *is* the advance permission |
| Instant bank transfer (push) | SEPA Instant; UAE Aani; Saudi SARIE | Pushes money from the banking app | ✅ Works | ⚠️ **Needs a mandate layer** on top of the instant rail |
| Cash / voucher | Pay-at-store vouchers | Pays in person | ❌ Poor fit | ❌ **Breaks** |

**Takeaway [Inference]:** the methods that already have **advance permission** (direct debit, VRP-style mandates, stored wallet tokens) are naturally agent-ready. The methods that rely on **one-time, in-the-moment approval** (bank redirects, QR, most wallets today) need a new layer before agents can use them unattended.

---

## 3. The bridge: delegated permission

Every serious agent payment design converges on the same idea: **separate the shopper's permission from the moment of payment.**

- **AP2** does it with signed mandates. An *intent mandate* records what the shopper allowed, e.g. a price limit, timing and conditions. A *cart mandate* records what was actually bought, and a *payment mandate* tells the network an agent was involved **[Fact]**.
- **Card networks** do it with tokens that carry spending limits and conditions **[Fact]**.
- **Bank rails already have the concept**: direct debit mandates and, in the UK, *commercial variable recurring payments*, whose first wave launched in June 2026 **[Fact]**. Outside Europe, Brazil's Pix Automático and India's UPI Autopay show mandates on instant rails at scale **[Fact]**.

### What a good agent mandate needs

| Field | Why it matters |
|---|---|
| **Who**: shopper, agent identity, merchant or merchant category | So the bank, PSP and merchant know who is acting for whom |
| **How much**: per payment, per period, in total | The main fraud and overspend control |
| **What for**: category, specific merchant, or specific basket | Stops a grocery agent from buying electronics |
| **How long**: start and expiry | Permission shouldn't last forever |
| **Step-up rule**: when to ask the human again | E.g. above €100, or for a new merchant |
| **Revocation**: how the shopper cancels | It must work from the bank or wallet app, and the merchant must be told |
| **Evidence**: signed record of the permission | Needed for disputes and audits |

**[Assumption]** Within two to three years, *"Is this method agent-ready?"* will be a standard question in PSP and merchant RFPs, just as *"Does it support recurring?"* is today.

---

## 4. What changes across the payments value stream

This is where it gets practical for PSPs, payment platforms and merchants.

### Onboard: the agent-ready merchant
- Merchants will declare whether they **accept agent-initiated payments**, and for which categories. **[Assumption]**
- Risk teams will want new onboarding data: refund policy clarity, digital-goods exposure, how the merchant identifies agents (e.g. via an agent identity protocol). **[Inference]**
- KYB itself doesn't change, but **merchant risk scoring gets a new dimension**: share of agent traffic and agent-driven disputes. **[Inference]**

### Enable: payment method enrolment
- Each payment method needs an **"agent capability" flag per merchant**: none, shopper-present only, or agent-alone with a mandate. **[Inference]**
- Where the scheme must approve merchants, schemes may add agent-specific terms, much as they did for recurring payments. **[Assumption]**

### Process: two flows, one contract
- The payment API needs one field that says **who initiated the payment**: shopper, agent with the shopper present, or agent alone under a mandate. Card schemes already separate customer-initiated from merchant-initiated payments; agents add a third case. **[Inference]**
- For local methods, the API's `next_action` must handle **"ask the human"** cleanly: a push notification or deep link to approve when a mandate limit is exceeded. **[Inference]**

### Refund
- Agents will make more **"wrong item"** purchases than humans. Expect higher refund rates at first, and design for fast, automated refunds per method, including methods without a native refund. **[Assumption]**

### Disputes and liability
- The hardest open question: **who is liable when an agent buys something the shopper didn't want?** The shopper, the agent provider, the merchant or the PSP? Signed mandates (AP2) and agent identity (Trusted Agent Protocol) exist mainly to answer this. **[Inference]**
- For bank-based methods without chargeback schemes, **dispute processes are thin today**. An agent era will push schemes and PSPs to formalise them. **[Assumption]**

### Risk, fraud and AML
- Transaction monitoring needs **agent identity as a signal**: a trusted agent buying within its mandate is low risk; an unknown agent at high velocity is not. **[Inference]**
- New fraud patterns: compromised agents, prompt-injected agents, mandate abuse. Monitoring rules must look at **the mandate as well as the payment**. **[Inference]**

### Compliance
- In the EU, the new payments package (PSD3 and the Payment Services Regulation) reached political agreement in November 2025, with formal adoption pending at the time of writing. It keeps strong customer authentication (SCA) and **shifts more fraud liability onto providers** **[Fact]**. How SCA applies to agent-initiated payments under a mandate is not settled. **[Inference]**
- Expect regulators to treat **the mandate set-up** as the moment that needs strong authentication, with exemptions for payments inside it. That mirrors how recurring payments work today. **[Assumption]**

---

## 5. Europe vs the Middle East

| | **Europe** | **Middle East (GCC)** |
|---|---|---|
| **Rails** | SEPA Instant is broadly mandated; Wero is live in e-commerce in Germany, Belgium and Luxembourg and rolling out in France **[Fact]**; UK commercial VRP Wave 1 is live **[Fact]** | Instant systems such as Aani (UAE) and SARIE (Saudi Arabia) are growing fast; mada dominates Saudi card payments **[Fact]** |
| **Wallets and BNPL** | Strong local wallets and BNPL | Wallets are a large share of UAE e-commerce; Tabby and Tamara lead regional BNPL **[Fact, vendor data]** |
| **Regulation** | PSD3/PSR pending; strong on consumer protection and liability | Central-bank-led, fast-moving; licensing regimes for wallets and BNPL **[Fact]** |
| **Consumer readiness** | Cautious, privacy-sensitive **[Assumption]** | High interest: one 2026 regional survey found 65% of consumers familiar with agentic AI **[Fact, vendor survey]** |
| **Likely first move [Assumption]** | Mandate-based A2A (VRP-style), then wallets adding agent tokens | Wallets and BNPL adding agent tokens; instant rails adding mandate layers, possibly led by central banks |

**[Inference]** Europe has the **mandate building blocks** (direct debit, VRP) but slower regulation. The GCC has **faster decision-making and high consumer appetite** but fewer mandate rails today. Both are open for whoever bridges local methods to agents.

---

## 6. What PSPs and payment platforms should build

### Now (next 6 months)
1. **Map your methods** against the grid in section 2. Publish which are agent-ready, and in which mode.
2. Add an **"initiated by" field** (shopper / agent-present / agent-alone) to the payment API and to reporting, even before volume arrives. You'll want the baseline data.
3. Support **agent tokens on the methods that already have them**: cards, major wallets, BNPL partners.
4. Add **agent identity** as a field in fraud and transaction-monitoring rules.

### Next (6–18 months)
5. Build a **mandate service** that sits above local methods: create, limit, step-up, revoke, and signed evidence for disputes.
6. Make **direct debit and VRP-style payments** the default for "agent alone" in markets where they exist.
7. Offer merchants an **agent-ready flag at onboarding**, with category controls.
8. Define **dispute and refund playbooks** for agent purchases per method.

### Later (18+ months)
9. **Tokenised A2A**: work with schemes on agent tokens for instant-payment rails.
10. **Agent-native disputes**: evidence packs that combine mandate, cart and agent identity.
11. **Protocol coverage**: support whichever agent protocols your merchants' traffic comes through, without rebuilding for each one.

### How to measure progress
| Metric | Why |
|---|---|
| % of payment volume by initiator (shopper / agent-present / agent-alone) | Shows adoption |
| Agent-ready coverage: % of volume on methods that support agent-alone | Shows readiness |
| Step-up rate: how often agents must ask the human | Shows friction; too high and agents won't use the method |
| Agent dispute rate vs human dispute rate | Shows whether controls work |
| Time to revoke a mandate (shopper action → merchant notified) | Shows trust and safety |

---

## 7. Risks and open questions

- **Protocol fragmentation.** Several protocols overlap. Betting on one is risky; an abstraction layer is safer. **[Inference]**
- **Liability.** Until it's settled, banks and schemes may limit agent-alone payments to low values. **[Assumption]**
- **Fraud moves to the agent.** A compromised or manipulated agent with a valid mandate is a new attack surface. **[Inference]**
- **Consumer trust.** One bad agent purchase in the news could slow adoption across a market. **[Assumption]**
- **Over-building.** Agent volume is still small. Teams should do the cheap, data-generating steps now (fields, flags, mapping) and stage the expensive ones. **[Inference]**

---

## Companion pieces

- **[PRD: Agent-ready payment method enrolment](prd-agent-ready-enrolment.md)**: the first build, drafted with my [`payments-prd-writer`](https://github.com/mohitchandna26/ai-pm-toolkit/tree/main/skills/payments-prd-writer) skill
- **[Live prototype](https://mohitchandna26.github.io/agentic-payments-lpm/)**: give an agent a mandate and watch when it can pay alone and when it must ask you

---

## Sources

Official and primary sources first; vendor and secondary sources marked.

- Visa: [Visa Intelligent Commerce announcement (April 2025)](https://corporate.visa.com/en/sites/visa-perspectives/press-releases/new-era-of-commerce-ai-stablecoins.html) · [Trusted Agent Protocol (October 2025)](https://corporate.visa.com/en/sites/visa-perspectives/press-releases/visa-unveils-trusted-agent-protocol-for-ai-commerce.html) · [Card spec for Machine Payments Protocol](https://corporate.visa.com/en/sites/visa-perspectives/innovation/visa-card-specification-sdk-for-machine-payments-protocol.html)
- Google: [AP2 announcement](https://cloud.google.com/blog/products/ai-machine-learning/announcing-agents-to-payments-ap2-protocol/) · [AP2 specification](https://ap2-protocol.org/specification)
- OpenAI and Stripe: [Delegated Payment Spec](https://developers.openai.com/commerce/specs/payment.md) · [Shared payment tokens](https://docs.stripe.com/agentic-commerce/concepts/shared-payment-tokens) · [Supporting additional payment methods for agentic commerce](https://stripe.com/blog/supporting-additional-payment-methods-for-agentic-commerce)
- Mastercard Agent Pay (secondary): [Digital Commerce 360, October 2025](https://www.digitalcommerce360.com/2025/10/16/visa-mastercard-both-launch-agentic-ai-payments-tools/)
- Protocol overviews (secondary): [Fireblocks: agentic payment protocols compared](https://www.fireblocks.com/blog/agentic-payment-protocols-compared) · [Applied Technology Index 2026](https://appliedtechnologyindex.com/research/2026-comparative-analysis-agentic-commerce-payment-protocols/)
- Mandates on instant rails: [Citi: Agentic Commerce, a new chapter for instant payments](https://www.citigroup.com/rcs/citigpa/storage/public/Agentic-Commerce-A-New-Chapter-for-Instant-Payments.pdf)
- Europe: [European Parliament: payment services deal (November 2025)](https://www.europarl.europa.eu/news/en/press-room/20251121IPR31540/payment-services-deal-more-protection-from-online-fraud-and-hidden-fees) · [Norton Rose Fulbright: PSD3/PSR readiness](https://nortonrosefulbright.com/en/insights/publications/2026/03/psd3-and-psr-from-provisional-agreement-to-2026-readiness) · [Wero e-commerce in Germany](https://wero-wallet.eu/news/wero-ecommerce-germany) · [Nexi: Wero for e-commerce (April 2026)](https://www.nexigroup.com/en/media-relations/news/2026/04/wero-for-ecommerce-in-germany/) · [Open Banking: UK commercial open banking scheme](https://www.openbanking.org.uk/insights/an-industry-first-the-uks-new-commercial-open-banking-scheme) · [FCA statement on UK Payments Initiative](https://www.fca.org.uk/news/statements/open-banking-launch-uk-payments-initiative-scheme)
- Middle East (vendor data): [Checkout.com: consumers welcome agentic commerce in MENA](https://www.checkout.com/blog/consumers-agentic-commerce-mena) · [Checkout.com: mastering payments in MENA](https://www.checkout.com/blog/master-payments-mena-saudi-arabia) · [Juspay: MENA payments landscape](https://juspay.io/blog/a-primer-on-the-payments-landscape-in-mena)

---

*Written from public sources and my own experience building payment products. Views are my own. Licensed under CC BY 4.0.*
