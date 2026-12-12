# PRD: Agent-ready payment method enrolment

> Drafted with [`payments-prd-writer`](https://github.com/mohitchandna26/ai-pm-toolkit/tree/main/skills/payments-prd-writer), then reviewed and edited. Companion to the paper [*Agents can pay with cards. What about everything else?*](paper.md). **Illustrative**: written for a generic payment platform serving PSPs and merchants.

**Brief given to the skill:**
*"PSPs want to know which local payment methods their merchants can offer to AI agents, and in which mode. Add agent capability to payment-method enrolment. Europe and Middle East first."*

---

## 1. Summary
AI agents are starting to buy on behalf of shoppers, but most local payment methods need the shopper to approve each payment. We will add an **agent capability** to each payment-method enrolment, so PSPs and merchants can see and control whether a method can be used by agents, and how. This is the smallest step that makes local methods visible to agent traffic and creates the data to decide what to build next.

## 2. Problem & evidence
- Agent payment protocols are live but mostly card-based. **[Fact]** (see paper, section 1)
- PSPs can't tell, per merchant and per method, whether an agent can complete a payment. **[Inference]**
- Without an "initiated by" signal, risk and monitoring teams can't separate agent traffic from human traffic. **[Inference]**
- Enterprise PSPs will start asking "which of your methods are agent-ready?" in RFPs. **[Assumption: validate with 5 PSP interviews]**

## 3. Goals & non-goals
**Goals**
- Every enrolment shows its agent capability: `none`, `shopper_present`, `agent_alone_with_mandate`
- PSPs can switch agent use on or off per merchant and method
- Every payment carries `initiated_by`, in the API, webhooks and reports

**Non-goals (this phase)**
- Building our own mandate service (phase 2)
- Supporting a specific agent protocol end to end (phase 2, by demand)

## 4. Users & journeys
**PSP integration engineer**
1. Calls `GET /merchants/{id}/enrolments` and sees `agent_capability` per method.
2. Calls `PATCH /enrolments/{id}` with `agent_enabled: false` to switch agent use off for one merchant.
3. Gets an `enrolment.agent_capability_changed` webhook when a scheme adds agent support.

**Risk analyst**
1. Filters payments by `initiated_by = agent_alone`.
2. Compares dispute and refund rates against shopper-initiated payments.

**Unhappy paths:** a scheme withdraws agent support (capability drops, with a webhook) · an agent payment arrives on a method with agent use disabled (rejected with an actionable error) · a mandate is revoked mid-checkout.

## 5. Requirements
| # | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| 1 | Add `agent_capability` to the enrolment object | Must | Values: `none`, `shopper_present`, `agent_alone_with_mandate`; documented per method |
| 2 | Add `agent_enabled` (PSP-controlled) to the enrolment | Must | Defaults to `false`; PATCH-able; audited |
| 3 | Add `initiated_by` to payments | Must | Values: `shopper`, `agent_shopper_present`, `agent_alone`; required on create for agent traffic |
| 4 | Reject agent payments when not allowed | Must | Error `agent_payments_not_enabled` with `next_action` |
| 5 | Webhook on capability change | Must | `enrolment.agent_capability_changed` within 5 minutes of a change |
| 6 | Accept agent identity on payments | Should | Optional `agent` object: provider, agent ID, signature reference |
| 7 | Reporting split by initiator | Should | Daily report and dashboard show volume, refunds and disputes by `initiated_by` |
| 8 | Capability matrix in docs | Should | Public page listing each method's agent capability by market |

## 6. Payments lifecycle check
| Stage | Change |
|---|---|
| Enrol | New `agent_capability` and `agent_enabled` fields |
| Pay | New `initiated_by`; checks against `agent_enabled` |
| Refund | No change; reporting split by initiator |
| Dispute | `initiated_by` and agent identity included in dispute data |
| Settle | No change; reports include initiator |
| Suspend | Suspending an enrolment also stops agent payments; separate agent-only switch-off available |

## 7. Risk, compliance & data
- Agent identity becomes a **transaction monitoring signal**; add rules for velocity by agent ID `[TBD: Risk]`
- Confirm how strong customer authentication applies to `agent_alone` payments per market `[TBD: Compliance]`
- Agent identity fields may be personal data when linked to a shopper; check retention rules `[TBD: Privacy]`

## 8. API & integration notes
- `GET /merchants/{id}/enrolments` → adds `agent_capability`, `agent_enabled`
- `PATCH /enrolments/{id}` → `{ "agent_enabled": true }`
- `POST /payments` → adds `initiated_by`, optional `agent { provider, agent_id, signature_ref }`
- New webhook: `enrolment.agent_capability_changed`
- All additive: no breaking change for existing integrations

## 9. Metrics
- **Primary:** % of active enrolments with `agent_enabled = true` (adoption by PSPs). Baseline 0, target `[TBD]` at 6 months
- **Secondary:** share of payment volume by `initiated_by`
- **Guardrails:** agent dispute rate ≤ shopper dispute rate × `[TBD]`; zero agent payments accepted where `agent_enabled = false`

## 10. Rollout
1. Ship fields and docs with `agent_capability` set from a reviewed method matrix
2. Pilot with 3 PSPs that already see agent traffic
3. Review data after 90 days; decide on a mandate service (phase 2)

## 11. Open questions
| Question | Owner | Date |
|---|---|---|
| Which agent protocols do pilot PSPs see most? | Product | `[TBD]` |
| How should SCA apply to `agent_alone` payments in the EEA and GCC? | Compliance | `[TBD]` |
| Should merchants (not only PSPs) control `agent_enabled`? | Product + PSP council | `[TBD]` |
