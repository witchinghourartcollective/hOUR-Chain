# GCUL USD Readiness Gate Workbook

**Status:** working checklist; no regulatory or production approval
**Last updated:** 2026-12-02

This workbook converts the business, compliance, and technical planning into evidence gates for Witching Hour Music. Checkboxes mean evidence has been collected and reviewed, not merely that a document has been drafted. Keep tax identifiers, personal identity documents, bank details, private keys, and confidential counsel advice outside this repository.

## Current owner-provided direction

- Legal entity (verified against Georgia SOS eCorp public registry, 2026-12-02): **Witching Hour Music, LLC** — Georgia domestic LLC, control no. 16037733, formed 2016-04-06 (originally filed as Witching Hour Studios LLC; name changed 2016-04-22), status Active/Compliance, 2026 annual registration filed 2026-03-16. Public record lists no members/managers.
- Related entity: **Witching Hour Art Collective LLC** (GA control no. 19010457) was administratively dissolved 2025-09-19. The GitHub org `witchinghourartcollective` carries that name; it must not be presented as the issuer, contracting party, or IP owner.
- Business objective: pursue a Witching Hour Music controlled GCUL Currency Operator and evaluate a real-value USD creator-settlement instrument.
- Current limitation: a GCUL Currency Operator must be created by the Platform Operator. The currently identified signer is a user account, and no Platform Operator signing profile is known.
- No public USD offer, dollar-backing/redemption claim, production USD transaction, reserve arrangement, or issuer approval is evidenced.

## Gate A — entity and product classification

| Evidence | Owner | Status | Evidence location / decision |
|---|---|---|---|
| Exact legal name, suffix, entity type, jurisdiction, formation date and good-standing status | Witching Hour Music owner / corporate counsel | Registry-verified; certificate pending | Public registry confirms name, GA LLC, control 16037733, formed 2016-04-06, Active/Compliance. Still order a GA Certificate of Existence for counsel/bank packages. |
| Ownership, beneficial ownership, governing person(s), and control | Owner / corporate counsel | Open — priority | Registry lists no members/managers and the registered agent is not the person driving this project. Need the operating agreement (member-managed vs. manager-managed, members, percentages) to show who may bind the LLC. |
| Approved business purpose and decision authority for a regulated payment product | Governing body / counsel | Open | Written resolution or equivalent, after the correct entity is verified. |
| Intended product, users, geographies, transfer model, and creator settlement flow | Owner / product lead | Draft objective only | Direct Currency Operator is the owner’s goal; define product terms without making redemption promises. |
| Product classification and federal/state path | Payments/stablecoin counsel | Open | Use `GCUL-USD-COUNSEL-INTAKE.md` to scope written advice. |
| External marketing guardrails | Counsel / business owner | Open | No issuer, approval, USD backing, or redemption claim until substantiated and approved. |

**Gate A exit:** signed-off entity facts, written product classification, documented chosen route, responsible approver, and a list of permitted/precluded activities. Gate A is **not complete** today.

## Gate B — issuer operating model and business evidence

| Work product | Required content / evidence | Current status |
|---|---|---|
| Issuer/partner model | Who issues, owns customer relationship, holds reserves, accepts redemptions, monitors transactions, handles complaints, and reports | Open; direct operation is a goal, not yet a validated route |
| Reserves and custody | Eligible asset plan under applicable law, bank/custodian, account control/segregation, liquidity, reconciliation, audits/reporting | No arrangements evidenced |
| Redemption | Eligible redeemers, amount, time, fees, service levels, exceptions, complaints, insolvency handling | No terms or process approved |
| Financial plan | Startup/ongoing legal, regulatory, reserve, banking, audit, compliance, security, cloud, support and contingency costs | Not prepared; DEM pilot amounts are not a USD business forecast |
| AML/CFT program | Risk assessment; policies/controls; customer due diligence; ongoing monitoring; case escalation; SAR decision/reporting; records; independent testing; officer; training | No issuer program or accountable officer evidenced |
| Sanctions and legal process | Risk assessment; screening; alert resolution; block/freeze/reject; lawful-order intake; evidence preservation and release procedures | No issuer program or tested workflow evidenced |
| Customer terms and data | Terms, disclosures, privacy/data map, retention, complaints, partner responsibilities, incident communications | Not drafted or approved |
| Governance and staffing | Governing-body approvals, accountable executives, compliance/operations/security roles, independent assurance | No issuer governance or staffing plan evidenced |

**Gate B exit:** counsel-approved operating model, funded and staffed policies, executed bank/custody/partner arrangements as applicable, approved terms, and demonstrable control operation. Gate B is **planning only** today.

## Gate C — GCUL and technical controls

| Control | Acceptance evidence | Current status |
|---|---|---|
| GCUL account authority | Confirmed Platform Operator, supported network/currency, account creation transaction, and registered signer | Missing; no Currency Operator account created |
| Test/prod separation | Separate projects, accounts, keys, service identities, endpoint configs, logs, data and release approvals | Test-planning key exists; production separation not designed/deployed |
| Transaction authorization | Policy validation before signing; correct network/account/asset/amount/destination; dual authorization; idempotency | Design only |
| Issuance/redemption lifecycle | State machine with limits, reserve confirmation, approvals, mint/burn, failure recovery and reconciliation | Not implemented |
| Compliance actions | Tested screening, hold/reject, freeze/block, authorized release, case evidence and lawful-order runbook | Not implemented; GCUL capabilities must be confirmed |
| Ledger/bank reconciliation | Daily outstanding supply to reserve and pending/redeemed amounts; exceptions escalated and closed | No USD reserve/ledger system exists |
| Key controls | KMS-bound signer allow-list, least privilege, monitored access, rotation/revocation, recovery and incident exercise | Test KMS key exists; production controls not established |
| Audit and observability | Immutable linked records for customer action, policy decision, approval, bank event, signer event and ledger finality | Design only |
| Independent security validation | Threat model, code review, penetration test, operational drill and finding closure | Not started |

**Gate C exit:** GCUL-granted account/authority, testnet lifecycle proof, tested transaction controls, independent security/compliance evidence, and written go-live approval from legal, compliance, business, security, and GCUL/issuer partner as applicable. Gate C is **not complete** today.

## Actions we can complete without external legal or GCUL authority

1. Preserve the owner-provided business name and direct-issuer objective as planning inputs, with verification caveats.
2. Prepare corporate-record checklist and counsel intake (`GCUL-USD-COUNSEL-INTAKE.md`).
3. Keep the technical KMS signer test-only; do not submit a Currency Operator transaction from the user account.
4. Build a non-production mock of approval, idempotency, audit, and reconciliation after the business model is reviewed. Do not connect it to real funds or claim it implements statutory controls.
5. Recheck regulator application status and GCUL onboarding instructions when the external responses arrive.

## Decisions/evidence that require people or authoritative sources

- Formation jurisdiction, exact legal form, owners, beneficial owners, and corporate approvals require the owner’s official business records.
- Product classification and direct issuer eligibility require qualified counsel and the relevant regulator.
- GCUL Platform Operator authority and Currency Operator eligibility require GCUL/Google confirmation and the authorized ledger signer.
- Reserves, custody, redemption, and funding require actual bank/custody arrangements and operational evidence.
- No document in this repository should be treated as an adopted compliance policy or regulator approval.
