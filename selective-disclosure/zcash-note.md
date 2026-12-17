# Disclosure to a chosen party on Zcash: a product view

*Brenda Palavicino, December 2026. Independent notes based on public documentation.*

## Where this comes from

Zcash introduced the idea that privacy can be the default while users still choose what to show. My [MPS-0043 notes](mps-0043-product-view.md) described its viewing key as coarse. Here I check that against the specs, with the same lens I used for [Zama](zama-fhevm-note.md) and [Aztec](aztec-note.md).

## 1. What Zcash offers today

- **Unified Full Viewing Key (`uview1`).** Shows incoming and outgoing payments, spends and the live balance of an account. It cannot spend.
- **Unified Incoming Viewing Key (`uivk1`).** Shows every payment and memo received by the account, past and future, across all its addresses. It does not show spends or change.
- **No revocation, no expiry.** Once shared, a viewing key keeps working. The only way to stop future visibility is to move funds to a new account. The practical advice is one account per auditing relationship.
- **A per-payment key exists in the protocol.** Each outgoing payment has its own key (`ock`) that can reveal that one payment. As far as I could find, no standard wallet flow exposes it.
- **ZIP 311, Payment Disclosures,** would let a sender prove one specific payment without revealing other transactions or addresses. It is still a **Draft**, covers Sapling only ("TODO: Add support for Orchard"), and has no reference implementation yet.

## 2. The same needs, mapped to Zcash

| What users need | Viewing keys (today) | ZIP 311 payment disclosure (draft) |
|---|---|---|
| **Scope:** one record, one period or one counterparty | Whole account. Narrower only by using separate accounts | One transaction: narrow |
| **Lifetime:** access that expires | No | Not applicable: it is a one-time proof |
| **Revocation** | No. Only a new account | Not applicable |
| **Verifiability:** proof of who disclosed what | The viewer reads the chain, but nothing proves who shared the key | Proves the sender controlled the spend; can be tied to a challenge |
| **Usability:** wallet and SDK | Export a key; meaning and risk are hard to explain | Not in wallets. The ZIP itself leaves UI standards as a TODO |

As in the other networks, there is a wide tool that works today and a narrow tool that is not ready. Zcash's narrow tool is the most specified of the ones I reviewed, and its own use cases (event contributions, donations, merchant disputes, exchange withdrawals) are exactly the "one payment, one party" problem.

## 3. Questions I would explore as a product person

- Which disclosure do real users need most often: one payment, one period, or a balance? The answer decides whether ZIP 311 alone is enough.
- In Latin America, freelancers paid in crypto must justify income to banks and tax authorities, and P2P traders are asked for proof of funds. What exactly do those verifiers accept today?
- How should a wallet explain that a viewing key is permanent? This is a UX problem before it is a protocol problem.
- ZIP 311 marks UI standards as a TODO. What should a verifier see to trust a payment disclosure?

## 4. How it compares

- **Zama fhEVM:** delegation can expire and be revoked but covers a whole contract; direct grants are narrow but permanent. See [zama-fhevm-note.md](zama-fhevm-note.md).
- **Aztec:** the incoming viewing key covers the whole account; a contract can deliver a permanent copy of one note. See [aztec-note.md](aztec-note.md).
- **Zcash:** the viewing key covers the whole account and is permanent; a one-payment proof is specified (ZIP 311) but not implemented for Orchard.

**Context:** in 2026 several grant proposals to Zcash Community Grants addressed this gap from the technical side, including a ZIP 311 implementation and a payment-receipts SDK. I did not find user research on what verifiers in Latin America actually accept.

**Sources:** [ZIP 311: Zcash Payment Disclosures](https://zips.z.cash/zip-0311); [ZIP 316: Unified Addresses and Unified Viewing Keys](https://zips.z.cash/zip-0316); [ZIP 32](https://zips.z.cash/zip-0032); [zec.eco: Spending Keys, Viewing Keys, and Unified Addresses](https://zec.eco/essays/keys-and-addresses/); [ZCG Meeting Minutes, 23 Oct 2026](https://forum.zcashcommunity.com/t/zcash-community-grants-meeting-minutes-10-23-2026/58488); [Grant Application: Zcash Selected-Payment Receipts SDK](https://forum.zcashcommunity.com/t/grant-application-zcash-selected-payment-receipts-sdk/57729).
