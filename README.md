# Agentic payments × local payment methods

**AI agents can now pay with cards. This repo looks at what happens to everything else (bank transfers, wallets, BNPL, direct debit) and what PSPs and merchants should build next.**

**[Try the live prototype →](https://mohitchandna26.github.io/agentic-payments-lpm/)**

## What's here

| Piece | What it is |
|---|---|
| 📄 [Paper: *Agents can pay with cards. What about everything else?*](paper.md) | The protocol landscape, why local methods are harder, the "delegated permission" bridge, impact across the payments value stream, Europe vs Middle East, and a Now / Next / Later roadmap |
| 📋 [PRD: Agent-ready payment method enrolment](prd-agent-ready-enrolment.md) | The first, smallest build, drafted with my [AI PRD skill](https://github.com/mohitchandna26/ai-pm-toolkit) |
| 🧪 [Live prototype](https://mohitchandna26.github.io/agentic-payments-lpm/) | Give an agent a mandate, send it shopping, and see when it can pay alone and when it must ask you |

## The argument in three lines

1. Agent payment rails (Visa Intelligent Commerce, Mastercard Agent Pay, ACP, AP2) work best today with **tokenised cards**.
2. Much of Europe and the Middle East pays with **local methods that need the shopper to approve each payment**, and that breaks when an agent pays alone.
3. The bridge is **permission in advance**: mandates and tokens with limits, categories, expiry and step-up rules.

## Method

Claims are tagged **[Fact]**, **[Inference]** or **[Assumption]**, and sources are linked. The market moves monthly; issues and corrections are welcome.

---

Maintained by [Mohit Chandna](https://www.linkedin.com/in/mohitchandna26/). Part of my [payments product playbook](https://github.com/mohitchandna26/payments-product-playbook). Views are my own. Licensed under CC BY 4.0.
