# Disclosure to a chosen party on Aztec: a product view

*Brenda Palavicino, December 2026. Independent notes based on public documentation.*

## Where this comes from

My [MPS-0043 notes](mps-0043-product-view.md) said Aztec's viewing key is coarse. Here I check that against Aztec's docs, with the same lens I used for [Zama's fhEVM](zama-fhevm-note.md). Aztec's mainnet, Alpha, has run Aztec Tierra (v6.0.0) since 3 November 2026. Aztec calls it early, unaudited software. Everything below is from the v6.0.0 docs.

## 1. What Aztec offers today

- **Viewing keys.** Each account has one master incoming viewing key. It decrypts the notes the account receives. The docs list it as not app-siloed and not rotatable, because it is part of the address. The outgoing viewing key is "reserved, not currently used".
- **Delivering a note to another party.** A contract can create a note owned by one user and deliver a copy to another address, for example an auditor, with `deliver_to`. The recipient can see that the note was created. It cannot spend it, and it cannot see when or if the note is spent. Aztec's docs list compliance "where the third party sees all the activity" as a use case.

## 2. The same needs, mapped to Aztec

| What users need | Viewing keys | Delivery to another party |
|---|---|---|
| **Scope:** one record, one period or one counterparty | All or nothing: every note received, in every app | One note: narrow. The developer decides it when the note is created |
| **Lifetime:** access that expires | No | No, the copy is permanent |
| **Revocation** | No. Only a new account | Past copies: no. Future copies: only if the contract is written to allow it (my inference, not documented) |
| **Verifiability:** checked against the chain, and who disclosed | Open question | The recipient sees the note. Constrained delivery guarantees it can find correctly encrypted content |
| **Usability:** contract language, wallet and SDK | No wallet feature found. The SDK can load an account's four privacy keys into another PXE, which, per its reference, reveals all of the account's activity | One call in Aztec.nr. Not used for third parties in the token standard. No wallet or SDK flow found |

As on Zama, there is a narrow tool and a wide tool. Unlike Zama, neither expires. On Aztec, the narrow tool is chosen by the developer when the note is created, not by the holder after the fact. A holder who wants to show one past payment to an auditor for a month has no single tool for it today.

## 3. Questions I would explore as a product person

- An auditor with a copy cannot see if the note was spent. Is that enough, or do auditors need balances?
- Without an outgoing viewing key, how does a holder show what they sent?
- The docs frame `deliver_to` compliance as a third party that sees all activity. Is that what regulators want, or do they ask for one record at a time? I could not find a public example of a team using it.
- Would app-scoped viewing keys help? Nullifier keys are already app-siloed. Viewing keys are not.

## 4. How it compares

- **Zama fhEVM:** delegation expires and can be revoked but covers a whole contract, and direct grants are narrow but permanent. On Aztec, neither tool expires or can be revoked. See [zama-fhevm-note.md](zama-fhevm-note.md).

**What I could not find:** no published audit report covers note delivery or viewing keys, and no AZIP proposes scoped or expiring viewing keys.

**Sources:** [Aztec docs, Keys (v6.0.0)](https://docs.aztec.network/developers/docs/foundational-topics/accounts/keys); [Aztec docs, Note delivery (v6.0.0)](https://docs.aztec.network/developers/docs/aztec-nr/framework-description/note_delivery); [Aztec docs, Wallets](https://docs.aztec.network/developers/docs/foundational-topics/wallets); [aztec.js PXE reference, v6.0.0](https://docs.aztec.network/typescript-api/v6.0.0/pxe.md); [AztecProtocol/aztec-standards](https://github.com/AztecProtocol/aztec-standards); [Aztec docs, Alpha network](https://docs.aztec.network/participate/alpha); [Aztec blog, Introducing Aztec Tierra, 3 November 2026](https://aztec.network/blog/introducing-aztec-tierra); [AztecProtocol/audit-reports](https://github.com/AztecProtocol/audit-reports); [AztecProtocol/governance, AZIPs](https://github.com/AztecProtocol/governance/tree/main/AZIPs).
