# Disclosure to a chosen party on fhEVM: a product view

*Brenda Palavicino, November 2026. Independent notes based on public documentation.*

## Where this comes from

While studying [MPS-0043](mps-0043-product-view.md), a problem statement about revealing specific private data to one chosen party (an auditor, a regulator, a counterparty), I compared how different networks handle it. Users need that access to be narrow, to expire and to be revocable. Of the networks I compared (Zcash, Aztec, Midnight and Zama), Zama was the only one where expiry and revocation are part of access control. These notes look at fhEVM through the same product lens.

## 1. What fhEVM offers today

- **Direct ACL grants.** A contract can allow an address to decrypt a specific encrypted value. A May 2026 OpenZeppelin audit describes the ACL as append-only: once granted, access to that value is permanent, so a previous recipient can still decrypt what they were given.
- **User decryption delegation.** A user can let a delegate, such as a backend service, decrypt on their behalf for a given contract, with an optional expiration date. The delegation can be revoked, and its expiration can be queried on-chain.

## 2. The same needs, mapped to fhEVM

| What users need | Direct ACL grant | Delegation |
|---|---|---|
| **Scope:** one record, one period or one counterparty | Per value: narrow | Per contract: the delegate can decrypt every value the user can see in that contract |
| **Lifetime:** access that expires | No | Yes, optional expiration date |
| **Revocation** | No (append-only) | Yes, for future access |
| **Verifiability:** proof of who disclosed what | Open question | Open question |

The two tools cover different halves of the need: one is narrow but permanent, the other is temporary and revocable but wide. A user who wants to show one item to an auditor for a month has no single tool for it today, unless the developer designs the contract around that case.

## 3. Questions I would explore as a product person

- Which use cases need per-value scope and which are fine with per-contract scope? A period audit and a regulator reading one record seem to need different things.
- How do developers explain to users that a direct grant cannot be undone? Is this a documentation, UX or protocol question?
- Is "revocation cuts future access only" enough for compliance teams? What was already decrypted cannot be un-read on any network.
- The docs warn about a common mistake when delegating from inside a contract. How often do developers hit it, and what would remove it?

## 4. A use case I have been developing

An [eligibility check for a trading venue](../eligibility-check/use-case.md): confirm that a user is over 18 and not in a restricted country without the venue seeing their documents, and let a regulator see one item only if it has the right to. It needs both halves of the problem: computing on private data, and disclosing one item to one party.

**Sources:** [Zama docs, user decryption delegation](https://docs.zama.org/protocol/solidity-guides/smart-contract/acl/delegation); [OpenZeppelin, TokenOps FHE contracts audit, May 7, 2026](https://www.openzeppelin.com/news/token-operations-fhe-contracts-audit).
