# GENIUS Act / PPSI Readiness Matrix

**Status:** gap assessment for planning; not a compliance program or legal determination
**Last reviewed:** 2026-12-02
**Scope:** possible U.S. dollar-denominated payment/settlement instrument using GCUL
**Current route (2026-12-02):** Witching Hour Music, LLC is **not** pursuing payment stablecoin issuance. Creator settlement will use an existing regulated issuer's stablecoin. Issuer-only rows below are retained for reference.

This matrix translates the FinCEN/OFAC PPSI fact sheet and OCC GENIUS Act rule materials into workstreams. The FinCEN/OFAC fact sheet describes a proposed rule. A lawyer must determine which duties apply to the actual legal issuer, product, activities, and jurisdictions, and update this matrix as final rules and agency guidance change.

| Workstream | Planning requirement | Current evidence | Gap / next evidence | Status |
|---|---|---|---|---|
| Issuer and regulatory classification | Identify issuer of record and determine applicable federal/state approval and licensing path | Entity verified in GA public registry: Witching Hour Music, LLC (control 16037733, Active/Compliance, formed 2016). Route: partner issuer (USDC on Base); direct GCUL Currency Operator operation is no longer pursued | Operating agreement / member records, certificate of existence, counsel classification memo, regulator pathway decision, application/approval or partner contract | Partial: owner input only |
| Business governance | Establish accountable management, governing-body oversight, and approval authority | No issuer governance structure recorded | Entity/ownership documents, board or equivalent approvals, delegated authority and minutes | Not started |
| AML/CFT risk assessment | Assess risks across products, customers, distribution, geography, and activity; refresh on material change | No issuer-specific risk assessment located | Approved risk assessment, methodology, risk appetite, periodic and event-driven review evidence | Not started |
| Written AML/CFT policies and controls | Maintain risk-based procedures and internal controls | No issuer AML/CFT program located | Counsel/compliance-reviewed program, control owners, operating evidence, governing approval | Not started |
| Customer identification and due diligence | Identify customers and beneficial owners as applicable; understand relationship purpose; maintain risk profiles and ongoing monitoring | No issuer onboarding or KYC/CDD system evidenced | Approved CIP/KYC/CDD workflow, vendor/partner roles, beneficial-owner capture, review and update logs | Not started |
| Suspicious activity reporting | Detect, investigate, document, and report suspicious activity as applicable | No issuer SAR process evidenced | Written escalation and SAR decision workflow, restricted filing access, case retention, regulator-ready evidence | Not started |
| Sanctions compliance | Maintain a risk-based sanctions program with screening, escalation, blocking/rejection, and retained records | No issuer sanctions policy or tested screening flow evidenced | Approved policy, screening coverage, false-positive handling, list updates, action/release controls, audit tests | Not started |
| Freeze/block/reject and lawful orders | Have technical capability, procedures, and trained operators to act on legally required restrictions | Current GCUL account is not a Currency Operator and no freeze/control implementation is evidenced | GCUL capability confirmation, legal authority mapping, dual-controlled case action, end-to-end test, order-response runbook | Not started |
| Independent AML/CFT testing | Independently assess program design and operation | No independent testing plan or results evidenced | Qualified independent tester, scope, schedule, findings, remediation and closure evidence | Not started |
| Compliance officer and training | Assign qualified accountable AML/CFT leadership and ongoing role-based training | No PPSI compliance officer or training program designated | Accepted appointment, authority/resources, eligibility review, curriculum and completion records | Not started |
| Recordkeeping and Travel Rule | Retain applicable funds-transfer records and transmit required information for covered transfers | No issuer retention or Travel Rule implementation evidenced | Counsel-defined scope, data model, secure retention, retrieval tests, counterparty exchange workflow | Not started |
| Information sharing and legal process | Handle applicable FinCEN information requests and lawful process securely and promptly | No issuer response procedure evidenced | Named intake/escalation owners, authority validation, response deadlines, preservation and delivery logs | Not started |
| Reserves and custody | Meet applicable reserve composition, custody, segregation, liquidity, reporting, and audit obligations | No bank, custodian, reserve account, reserve assets, or reconciliation evidence recorded | Approved reserve policy, executed agreements, daily reconciliation, statements, reporting and audit evidence | Not started |
| Redemption | Provide clear, operationally tested redemption terms and timely settlement | No USD redemption promise or process approved | Legal terms, eligibility, price, timing, fees, exceptions, liquidity, customer support and burn/payment reconciliation | Not started |
| Capital, risk management, audits, supervision | Meet issuer-specific prudential, operational, audit, reporting, and supervisory requirements | No issuer risk framework or application evidence recorded | Counsel/regulator-mapped obligations, capital/liquidity analysis, risk limits, audits, reports and examination process | Not started |
| Key management and transaction authorization | Separate production/test keys; tightly constrain signing; monitor and audit key use | Dedicated KMS key exists for test planning; no GCUL Platform Operator account or production signer verified | GCUL role assignment, production approval, separated keys/projects, restricted signer, multi-person policies and drills | Partial technical groundwork only |
| Ledger reconciliation and audit trail | Link customer instruction, policy result, approval, bank/custody event, and final ledger transaction | Existing DEM test account query is not a USD control system | Immutable event/audit schema, reconciliation job, exception queue, retention and independent test evidence | Not started |
| Privacy and security | Protect personal data, credentials, transaction information, and operational systems | Existing repository safety rules prohibit committing secrets and wallet material | Data inventory, privacy/security assessments, least-privilege access, encryption, retention/deletion and incident plan | Not started |
| Customer disclosures and complaints | Provide accurate product, risk, redemption, privacy, and complaint disclosures | No USD customer terms or disclosures drafted/approved | Counsel-reviewed terms, marketing controls, complaint intake/response metrics and record retention | Not started |

## Current readiness summary

- **Business:** entity verified (Witching Hour Music, LLC, GA) and route decided: no WHM issuance; creator payouts in a third-party regulated stablecoin (USDC on Base) from company funds. Open: operating-agreement evidence, money-transmission analysis for any pass-through flow, payout sanctions screening and tax reporting.
- **Ledger:** non-production KMS key groundwork exists. The known current ledger signer maps to a user account. The required Platform Operator authority and Currency Operator account are not established.
- **Compliance:** no issuer-level AML/CFT or sanctions program, officer, training, independent test, SAR workflow, or production screening/blocking system is evidenced.
- **Conclusion:** issuer-only rows above do not apply under the current route. This repository does not support a claim of issuer readiness, regulatory approval, production USD capability, or permission to issue/market a payment stablecoin.

## Immediate work queue

1. ~~Confirm legal entity name, jurisdiction, status~~ (done 2026-12-02 via GA SOS registry). Still confirm ownership and who can approve regulated financial activity using the operating agreement.
2. Commission U.S. stablecoin/payments counsel to classify the actual product and compare direct issuer versus regulated partner versus test-only routes.
3. Write product terms as an internal decision memo: dollar claim, redemption rights, holders, transferability, distribution geographies, fees, and creator use case.
4. Ask GCUL/Google to confirm the Platform Operator-controlled account workflow, whether a Currency Operator may manage USD on the intended network, signer registration, and controls for freeze/block/reject.
5. Only after the first four items, draft tailored reserve, compliance, customer, and regulator materials. Assign actual owners; do not fill owner names or completion dates speculatively.

## Sources

- FinCEN/OFAC, [Fact Sheet: Proposed Rule to Implement the GENIUS Act’s AML and Sanctions Program Requirements](https://www.fincen.gov/system/files/2026-04/FactSheet-PPSI-program-NPRM.pdf).
- OCC, [GENIUS Act Regulations: Final Rule](https://occ.gov/news-issuances/bulletins/2026/bulletin-2026-50.html).
- OCC, [GENIUS Act issuer page and application status](https://www.occ.gov/topics/charters-and-licensing/genius-act/index-genius-act.html).

Recheck current rule status before external use. This document is an internal engineering and planning aid, not legal advice or a representation that any control is operational.
