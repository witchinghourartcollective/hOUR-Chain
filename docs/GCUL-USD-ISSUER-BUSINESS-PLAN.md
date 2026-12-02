# GCUL USD Issuer Business Plan (Working Draft)

**Status:** internal planning draft; not a regulator submission, offer, or legal opinion
**Last reviewed:** 2026-12-02
**Decision status:** the owner identifies Witching Hour Music as the legal business name and has stated a goal of pursuing its own GCUL Currency Operator and a real-value USD currency. Exact entity records, regulatory pathway, and launch are not verified or approved.

## Purpose

Prepare Witching Hour Music and hOUR Chain to evaluate a possible USD-denominated settlement instrument on Google Cloud Universal Ledger (GCUL). The working use case is creator-related settlement, such as paying music contributors, if the business, legal, banking, and ledger arrangements support it.

The owner has identified **Witching Hour Music** as the legal business name. The exact registered legal name and suffix, entity type, jurisdiction, formation status, ownership, and governing records have not been verified in this repository. This document does not say that Witching Hour Music or hOUR Chain is a permitted payment stablecoin issuer, a Currency Operator, a bank, a money transmitter, or an approved financial institution. A GCUL ledger account is a technical ledger role and does not grant regulatory authority.

## Current project position

- hOUR Chain is a pre-alpha creator protocol. It is not the GCUL network and is not represented here as an independent production mainnet.
- The current GCUL work is on `integration-testing` and has used DEM test currency. The prior 250 DEM creator-pilot work is separate from a USD product and is not USD issuance, redemption, or reserve evidence.
- Google Cloud project access and Cloud KMS possession do not confer GCUL Platform Operator authority.
- The GCP project `hour-blockchain` contains a dedicated asymmetric KMS key named `hour-chain-usd-operator` in the `hour-chain-gcul` global key ring. It is a test-planning key only; do not use it for production or treat its existence as an account or approval.
- The ledger account previously queried for the existing owner key was a user account, not a Platform Operator. The Platform Operator account and its signer remain unconfirmed.
- A request for GCUL onboarding and a test-only Currency Operator path has been sent to Google support; response and account creation are pending.

## Business choices that remain open

These are decision gates. Do not silently fill them in as facts.

1. **Legal issuer:** use the owner-provided business name Witching Hour Music, then verify the exact registered legal entity name and suffix, jurisdiction, formation status, ownership, governing body, and authorized decision-makers from corporate records.
2. **Regulatory route:** the owner’s stated goal is direct issuance through a Witching Hour Music controlled GCUL Currency Operator, subject to written advice from qualified U.S. payments/stablecoin counsel and acceptance by GCUL. Counsel should classify the proposed instrument and activities and compare at least:
   - pursuing approval as an issuer under the applicable federal or state framework;
   - partnering with an already authorized issuer for issuance and redemption; and
   - keeping the instrument as non-redeemable test currency with no dollar claim or public distribution.
3. **Product promise:** decide whether any future unit is redeemable, by whom, at what price, for which holders, on what timeline, and under what terms. Do not market “USD-backed,” “redeemable,” “1:1,” or equivalent wording until counsel and evidence support the exact claim.
4. **Customers and reach:** define eligible customer types, geographies, onboarding, distribution, transfer restrictions, and whether the unit is intended for creator payouts, general payments, or another limited use.
5. **Reserves and liquidity:** identify the proposed reserve assets, custodian/depository institution, account ownership and segregation, reconciliation, liquidity, audits/attestations, and redemption funding. No bank, reserve, or custody arrangement is currently evidenced in this repository.
6. **Economics:** model setup and recurring legal, regulatory, banking, reserve, audit, compliance, technology, customer-support, and redemption costs. State assumptions and downside cases; do not treat the DEM pilot fee as a USD business forecast.
7. **Governance and staffing:** name accountable executive, compliance lead, operations lead, security lead, independent tester, and governing-body approver only after those people accept the roles and meet applicable requirements.

## Draft operating model to evaluate

If counsel confirms a lawful path and the business selects direct issuance, the issuer would need to control issuance and redemption policy, customer eligibility, reserve management, transaction monitoring, sanctions response, records, complaints, and regulatory reporting. GCUL could be evaluated as a ledger rail, but it would not replace these issuer functions or the required bank, custodian, regulator, or compliance providers.

If a qualified partner issues the instrument, the partnership agreement must clearly allocate issuer-of-record responsibility, customer relationship, KYC/CDD, transaction monitoring, freezes, redemptions, records, incident handling, and customer disclosures. A technology integration must not imply Witching Hour itself is the issuer.

## External dependencies

- GCUL must confirm supported network, Currency Operator eligibility, the Platform Operator account/signature process, USD denomination rules, and applicable terms. The current key is not registered to a Currency Operator account.
- A legal and regulatory review must determine whether the proposed instrument is a payment stablecoin and which federal/state requirements apply to the actual issuer and distribution model.
- A bank/custodian and reserve operating model must be selected and documented before any claim of dollar backing or redemption.
- The OCC’s GENIUS Act page stated on 2026-12-02 that it was not yet accepting issuer applications; recheck the relevant regulator and state pathway before selecting an application route.

## Go/no-go gates

### Gate A — concept and classification

- [x] Record owner-provided business name: Witching Hour Music.
- [ ] Verify the exact registered legal name/entity type, jurisdiction, good standing, ownership, and beneficial owners from authoritative corporate records. Do not put EINs, home addresses, identity records, or other sensitive material in this repository.
- [ ] Approve a product description, intended users, use cases, jurisdictions, and transfer model.
- [ ] Obtain a written counsel memo on product classification, issuer obligations, licensing/application path, and launch restrictions.
- [ ] Record whether the direct-issuer goal is legally and commercially feasible; compare a regulated issuer partner and a test-only path before committing to issuance.

### Gate B — issuer readiness

- [ ] Complete the appropriate regulator application/approval or execute a reviewed partner agreement.
- [ ] Obtain banking, custody, reserve, liquidity, and redemption arrangements.
- [ ] Approve customer terms, disclosures, complaints process, privacy/data handling, and record-retention schedule.
- [ ] Appoint responsible officers and governing-body oversight.
- [ ] Fund and staff the AML/CFT and sanctions program, independent testing, and customer support.

### Gate C — technical readiness

- [ ] Receive GCUL written confirmation and the correct Platform Operator-created account path.
- [ ] Keep testing and production networks, projects, accounts, keys, service identities, and data separate.
- [ ] Implement and independently test issuance caps, dual control, screening, transaction limits, redemption, freeze/block/reject, reconciliation, audit, recovery, and incident procedures.
- [ ] Complete security assessment and end-to-end test evidence on an authorized non-production network.
- [ ] Obtain documented legal, compliance, security, business, and regulator/partner go-live approvals.

## Source notes

This draft is informed by the [FinCEN/OFAC PPSI AML/CFT and sanctions proposed-rule fact sheet](https://www.fincen.gov/system/files/2026-04/FactSheet-PPSI-program-NPRM.pdf), the [OCC GENIUS Act final-rule bulletin](https://occ.gov/news-issuances/bulletins/2026/bulletin-2026-50.html), and the [OCC GENIUS Act application-status page](https://www.occ.gov/topics/charters-and-licensing/genius-act/index-genius-act.html), checked 2026-12-02. The FinCEN/OFAC fact sheet describes a proposal; requirements and agency guidance can change. Revalidate sources and obtain counsel review before relying on this draft.
