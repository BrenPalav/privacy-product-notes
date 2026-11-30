# Eligibility check use case: a perps venue

*Brenda Palavicino, November 2026. Independent notes, not an official Midnight document.*

> **User story.** As a perps venue, I want to confirm that a user is of legal age and not a resident of a restricted country, without storing their documents, so I can meet my obligations with less risk and friction than traditional KYC.

## The problem

Venues must keep out users they are not allowed to serve. The two tools they have today both fall short:

- Blocking by IP address is easy to get around with a VPN, so it does not prove much.
- Traditional KYC drives users away and forces the venue to store passports and personal data, which creates a security risk and a legal burden.

**Scope note.** This applies to venues licensed to serve these users. Better verification does not make an unlicensed venue able to serve restricted users.

## Who has it

- **The venue:** needs evidence of eligibility without becoming a store of sensitive data.
- **The user:** wants to trade without handing over a passport to every platform.
- **The regulator:** needs to trust the check and to get specific data when it has the right to ask.

## Requirements

| Priority | Requirement |
|---|---|
| MUST | The venue learns only whether the user passes the age and residence check. It never receives the document or the underlying data. |
| MUST | A proof is accepted only if it comes from a credential issued by an issuer the venue trusts, and the credential has not expired or been revoked. |
| MUST | A proof is bound to the user's account, so it cannot be reused by someone else. |
| SHOULD | One person cannot open many accounts with the same credential. The account-bound marker in step 4 (a nullifier) can enforce this. |
| SHOULD | The proof is generated in under X seconds on a mid-range phone. X is an open question. |
| SHOULD | The user completes the check without holding crypto or paying fees. |
| SHOULD | There is a defined way to disclose specific data to a regulator on request, limited in scope and in time. |

## Success metrics

Targets set once there is a baseline from the current KYC flow.

| Metric | What it tells us |
|---|---|
| Onboarding completion rate | Share of users who start the check and finish it, compared with traditional KYC. |
| Time to verify | Time from starting the check to a pass or fail answer. |
| Personal data stored by the venue | Should be zero: no documents, dates of birth or addresses on the venue's side. |
| Proof rejection rate | Share of proofs rejected, and why (expired credential, untrusted issuer, rule not met, invalid proof). |

## Out of scope for a first version

- Detecting the user's current location. A credential proves residence when it was issued, not where the user is now.
- Choosing or certifying the issuers.
- Ongoing transaction monitoring.

## Questions I would ask first

- Who issues the credential, and why would the venue and the regulator trust that issuer?
- Could a bank be the issuer? Banks verify identity to issue cards; credit cards usually require legal age, debit cards less so.
- Would a regulator accept a proof, or does it require the venue to keep records?
- If a regulator asks for the data later, who holds it and who discloses it?
- Who pays for generating the proof: the user or the venue?
- Is residence enough, or does the rule also depend on nationality? Some restrictions, such as those on "US persons", also cover citizens who live abroad.
- When the check fails, what does the user see, and is there a way to retry or appeal?

## How the check could work

A generic pattern for verifying a credential with a zero-knowledge proof.

| Step | What happens | Who sees the personal data |
|---|---|---|
| 1. Issue | An issuer (for example, a KYC provider or a bank) checks the user's documents once and gives the user a signed credential with attributes such as date of birth and country of residence. | The issuer and the user |
| 2. Policy | The venue publishes its rule: age of 18 or more, country not on the restricted list, issuer on the trusted list, credential still valid. | No one |
| 3. Prove | The user's device creates a zero-knowledge proof that says: "I hold a valid credential from a trusted issuer, and its attributes meet the rule." The data stays on the device. | Only the user |
| 4. Verify | The venue, or a contract, checks the proof. The answer is pass or fail. A marker tied to the account prevents the same credential from being reused elsewhere. | No one |
| 5. Disclose | If a regulator later has the right to see specific data, someone has to reveal it: the user or the issuer, for that item only. | The regulator, for that item |

**What this does not remove.** Someone still checks the documents: the issuer. The check moves away from the venue; it does not disappear. Whether a regulator accepts a proof instead of records is an open question.

**What I tried myself.** See [contracts](contracts/README.md).

## How it links to MPS-0043

The use case needs both halves of Midnight's promise:

| Half of the promise | In this use case | Status, as I understand it |
|---|---|---|
| Prove a fact without revealing the data | Steps 3 and 4: the user proves age and residence | This is what Compact is designed for |
| Reveal specific data to one chosen party | Step 5: the regulator asks for one record | The gap described in [MPS-0043](../selective-disclosure/mps-0043-product-view.md): today there is only a whole-wallet, permanent viewing key |

So the last SHOULD depends on the problem in MPS-0043 being solved. A first version could ship the proof and state clearly that scoped disclosure is not available yet.

## Three points to raise with engineering

- **The proof must check the issuer's signature itself.** MPS-0029 explains, with `ownPublicKey()` as the example, that data supplied by the user's device is not trusted unless the proof constrains it. If the signature check is skipped, anyone could claim to hold a credential. Midnight's compact-runtime documents a `jubjubSchnorrVerify` function; whether it can be used inside a circuit for this check is a question for engineering.
- **Where the proof is generated.** On the user's device it is private but can be slow. A proving service is faster but adds a party to trust: Midnight's docs say a remote proof server sees the private inputs in the clear, and do not recommend one outside a trusted execution environment. That choice also decides who pays.
- **Precomputed attribute or range check.** The issuer could include a precomputed "over 18" attribute, so the circuit compares with `==` instead of `>=`. In my test, the same check took 44 rows (k=9) with `>=` and 36 rows (k=6) with a precomputed true or false attribute. The cost: less flexibility when thresholds differ by jurisdiction (18 vs 21).

## How it connects to MPS-0014

[MPS-0014, Proof Verification in Compact](https://github.com/midnightntwrk/midnight-improvement-proposals/blob/main/mps/mps-0014-proof-verification-recursion.md), by Karmel E., is Proposed. If age and residence come from two different issuers, combining them into one proof that shows it is the same person in both is its Use Case 2: a regulated DEX that needs "over 18" from one service and "non-US resident" from another. Until it ships, a first version can use a single issuer that attests both attributes, or verify two separate proofs.

## Related proposals

MIP-0032 and MPS-0049 cover credentials and revocation; I have not reviewed them in depth yet. Custom spend logic, once it ships, could let a token require a valid eligibility proof before it can be spent.

*This is a generic pattern used to frame the problem, not a design for Midnight. The mechanism is a decision to make with engineering.*
