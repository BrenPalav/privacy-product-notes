# MPS-0043: selective disclosure to a chosen party, a product view

*Brenda Palavicino, November 2026. Independent notes, not an official Midnight document.*

## 1. The problem

Midnight promises selective disclosure. Proving facts without revealing data works. Revealing specific data to one chosen party has a single instrument today, the wallet **viewing key**, and it is too coarse:

- **Whole wallet.** No narrower key per payment, counterparty or period.
- **Permanent.** It cannot be revoked without changing address.
- **Incoming only.** It shows what was received, not what was spent.

Proving a single payment is manual and not tied to the sender. Contracts have the same gap: a value is private or public to everyone.

## 2. Who has it

- **Holders** (individuals, companies, funds) who must prove something.
- **Auditors** reviewing one period.
- **Regulators** requesting one record.
- **Counterparties** who need proof of a payment.
- **Delegated monitoring services** whose access must be able to end.

## 3. Why it matters

To comply, a holder either **overshares**, which defeats the privacy that brought them to Midnight, or **shares nothing** and stays out of regulated use cases. Without revocation, every grant is a permanent risk. Disclosure is usually driven by an obligation, so the real question is **who controls the scope**.

## 4. The gap

| What users need | What exists today |
|---|---|
| **Scope:** one record, one counterparty or one period | Whole wallet |
| **Lifetime:** access that expires | Permanent |
| **Revocation** without changing address | Not possible |
| **Verifiability:** checked against the chain, and who disclosed | Manual, not tied to the sender |
| **Usability:** Compact, wallet and SDK | No contract-side equivalent |

## 5. The use cases do not need the same thing

| Use case | What it seems to need |
|---|---|
| Regulator reads one record | The actual data for one item |
| Audit of a period | A proof may be enough |
| Ending a monitoring service | A real cut-off going forward |
| Proof of payment | Verifiable and tied to the sender |

So the first product decision is priority, before any design.

## 6. A starting hypothesis, to validate

**Start with period-based audits.** It is the clearest overshare today, the holder controls who and what, and it looks like the simplest first step. I would validate it early with regulators and partners, because adoption is decided there.

**What would change my mind:** partners asking first for another case, or a regulator requiring the actual data instead of a proof.

## 7. How we would know it works

- **Builders:** dApps that integrate it.
- **Users:** grants created, expired and revoked.
- **Outside acceptance:** auditors and regulators accept what they receive.

## 8. How others handle it (first pass)

- **Zcash:** the same coarse, whole-account viewing key, permanent once shared. A one-payment proof (ZIP 311) is specified but still a draft and not implemented for Orchard. See [zcash-note.md](zcash-note.md).
- **Aztec:** the incoming viewing key is also coarse: it covers every note the account receives, in every app, and cannot be rotated. A contract can deliver a copy of one note to a chosen party, such as an auditor, but the developer decides this when the note is created and the copy is permanent. See [aztec-note.md](aztec-note.md).
- **Zama:** user decryption can be delegated with an expiry date and revoked, but a delegation covers a whole contract, and direct access grants are permanent. See [zama-fhevm-note.md](zama-fhevm-note.md).

One limit applies to everyone: what was already read cannot be un-read. Revocation only cuts future access.

## 9. Questions I would ask first

- Which use case are partners asking for today, and which one blocks a real deployment?
- Does each case need the actual data, or is a proof enough?
- Is cutting future access enough for users to call it revocation?
- Should a grant be visible on-chain or stay private?
- Is disclosure started by the holder after the fact (MPS-0043), enforced at transfer (custom spend logic), or both?

*These notes stop at the problem on purpose. The mechanism is a decision to make with engineering.*

**Sources:** [MPS-0043](https://github.com/midnightntwrk/midnight-improvement-proposals/blob/main/mps/mps-0043-selective-disclosure.md); [Zama docs, user decryption delegation](https://docs.zama.org/protocol/solidity-guides/smart-contract/acl/delegation); MIP-0028 draft (custom spend logic), PR #335 in midnightntwrk/midnight-improvement-proposals.
