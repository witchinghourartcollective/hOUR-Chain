# GCUL USD Technical Design and Readiness

**Status:** design and readiness draft; no production implementation or approval
**Last reviewed:** 2026-12-02

## Current technical facts

- GCP project in use: `hour-blockchain`.
- A global Cloud KMS key ring `hour-chain-gcul` contains asymmetric signing keys named `hour-chain-owner`, `hour-chain-user2`, and `hour-chain-usd-operator`.
- `hour-chain-usd-operator` is a test-planning key. Its public key is not copied into this repository. The key is not evidence of a GCUL account, role, or production signer.
- The existing owner key was matched in a prior read-only ledger query to a GCUL `1:USR:DEM` user account. That account is not the Platform Operator and cannot create a Currency Operator.
- No Platform Operator account ID or registered Platform Operator signing profile has been identified. No Currency Operator creation transaction has been submitted.
- The owner’s stated goal is to pursue a Witching Hour Music controlled Currency Operator. This does not change the ledger authorization requirement: a Platform Operator must create it.
- Prior read-only queries found an Account Manager for DEM integration testing and a user account with payer, receiver, contract creator, and contract participant roles. Re-query current ledger state before making operational decisions.
- The current 250 DEM pilot is a test-currency flow. It is not a real-value USD flow and must not be wired to a production issuer service.

## Target architecture (proposed)

Keep issuer functions in an isolated service boundary. The existing creator application and hOUR Chain event processing should request a policy decision; they should never receive signing-key material or directly mint/redeem a regulated asset.

```text
Creator app / authorized partner
              |
              v
Issuer orchestration API -- identity, eligibility, limits, idempotency
       |              |              |
       v              v              v
 Compliance       Approval       Case / audit
 screening         service         records
       \              |              /
        \             v             /
         ---- Issuance policy engine ----
                         |
                         v
                 Signer boundary (KMS)
                         |
                         v
                Authorized GCUL account
                         |
             reconciliation / monitoring
                         |
              bank/custody reserve ops
```

This is a conceptual separation of responsibilities, not a claim that any boxes are deployed. A regulated issuer or partner remains accountable for legal, compliance, reserve, and customer obligations. GCUL must confirm its supported transaction and control model before implementation choices are finalized.

## Required controls to design and prove

### Identity and authorization

- Obtain the correct GCUL account and role through the documented ledger hierarchy; distinguish Google Cloud IAM from GCUL ledger roles.
- Use separate, least-privilege identities for deployment, read-only monitoring, transaction proposal, signing, and emergency administration.
- Require independent approval for policy changes, key administration, high-value issuance/redemption, and break-glass actions.
- Bind each transaction to an authenticated customer/order, explicit policy decision, unique idempotency key, approver, and immutable audit record.

### Key custody

- Preserve current test key only for authorized non-production work. Do not export or commit private key material.
- Establish separate production project/key ring/key only after legal pathway, account, GCUL network, and KMS compatibility are confirmed.
- Define key purpose, key admins, signers, rotation, disable/revoke, backup/recovery, monitoring, and incident procedures. Use multi-person approval for key policy changes where supported.
- Prove that service code cannot invoke arbitrary signing; validate transaction type, network, account, amount, currency, destination, and policy approval before KMS signing.

### Issuance, redemption, and reserves

- Enforce issuance only after documented reserve/settlement confirmation and authorized approval; reconcile total outstanding units against eligible reserves and pending transactions.
- Define mint/burn state machines, supply caps, duplicate/replay protection, pending/failed/reversed states, cutoffs, fees, and operational reconciliation.
- Keep reserve ledger data and bank/custodian statements tied by controlled identifiers and daily reconciliation evidence.
- Implement redemption eligibility, price, limits, service-level targets, exception handling, and completed burn/payment reconciliation.

### AML/CFT and sanctions operations

- Screen onboarding and relevant transactions against the program’s approved customer, beneficial-ownership, geographic, and sanctions policies.
- Provide authorized human review, escalation, case management, SAR decision workflow, record retention, and regulator/law-enforcement response handling.
- Support controlled block/freeze/reject actions with legal basis, dual authorization, reason codes, timestamps, evidence, appeal/release flow where required, and immutable audit history.
- Define how external GCUL transactions and partner/customer records are linked for recordkeeping and applicable Travel Rule duties.
- Do not log sensitive identity documents or unnecessary personal data in public ledger comments or ordinary application logs.

### Reliability and security

- Make operations idempotent and recoverable from timeout, duplicate delivery, partial bank/ledger completion, and signer/network outage.
- Monitor issuance/redemption totals, reserve reconciliation, failed/held transfers, KMS usage, policy denials, privileged access, and ledger finality.
- Maintain runbooks for incident containment, compromised credentials, erroneous issuance, court/regulatory orders, customer communications, and business continuity.
- Run threat modeling, code review, penetration/security testing, dependency review, access review, and independent control testing before production.

## Implementation sequence

1. **GCUL access gate:** obtain written answer on Platform Operator identity/signing, network, USD denomination, account creation, and any test-only restrictions. Keep the current account read-only for discovery.
2. **Policy gate:** after entity and legal-path decisions, define the actual issuer/partner obligations, transaction limits, customer/asset model, freeze authority, and records.
3. **Sandbox gate:** implement an isolated mock issuer adapter first; test approvals, idempotency, reconciliation, and audit behavior without real value.
4. **Authorized ledger test:** only after GCUL grants correct permissions, connect the test adapter and demonstrate issuance/redemption lifecycle and controls on the approved test network.
5. **Independent readiness gate:** complete external security and compliance testing, operational drills, and documented approvals before any production key or real-value transaction.

## Gate C status as of 2026-12-02

| Item | Status | Evidence / next action |
|---|---|---|
| Google Cloud project access | Verified for read-only Cloud KMS inspection | Project `hour-blockchain` is selected in the local gcloud configuration. Cloud project IAM does not imply GCUL ledger authority. |
| Dedicated test-planning key | Present | `hour-chain-usd-operator` exists in the `hour-chain-gcul` global key ring. No public or private key bytes are stored here. |
| Existing signer role | Read-only query previously matched it to a `1:USR:DEM` user account | Re-query before any transaction; user role is not Platform Operator role. |
| Platform Operator authority | Missing | Ask Google/GCUL to identify the Platform Operator and provide the authorized account/signing workflow. Do not submit `CreateCurrencyOperator` from the user account. |
| Currency Operator account | Not created | Requires the authorized Platform Operator transaction and GCUL confirmation of network/currency support. |
| Issuer service and controls | Design only | No issuer orchestration API, policy engine, screening, freeze/block workflow, reserve reconciliation, or production integration is evidenced. |
| Production readiness | Not ready | Do not create/use production keys or process real-value USD until legal, GCUL, banking, compliance, and security gates pass. |

## Out of scope until approved

- No production USD mint, burn, transfer, redemption, or reserve representation.
- No production key creation or use.
- No public claims of dollar backing, redemption, issuer status, GCUL Platform Operator status, or regulatory approval.
- No change to the current DEM pilot or hOUR Chain token plans through this design document.

## Review sources

- [FinCEN/OFAC PPSI proposed-rule fact sheet](https://www.fincen.gov/system/files/2026-04/FactSheet-PPSI-program-NPRM.pdf)
- [OCC GENIUS Act final-rule bulletin](https://occ.gov/news-issuances/bulletins/2026/bulletin-2026-50.html)
- [OCC issuer application-status page](https://www.occ.gov/topics/charters-and-licensing/genius-act/index-genius-act.html)
- GCUL account creation and transaction authority must be rechecked against the current Google Universal Ledger documentation and project-specific onboarding response before implementing a signer.
