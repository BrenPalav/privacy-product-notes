# Privacy product notes

Product notes on privacy in blockchains: selective disclosure, private eligibility checks and how different networks handle them.

These notes are my own product work, written while studying Midnight and other privacy networks in 2026. They are independent notes, not official documents of any project.

## What is here

| Folder | What it is |
|---|---|
| [selective-disclosure/mps-0043-product-view.md](selective-disclosure/mps-0043-product-view.md) | A product view of MPS-0043 (disclosure to a chosen party): the problem, who has it, the gap and how other networks handle it. |
| [selective-disclosure/zama-fhevm-note.md](selective-disclosure/zama-fhevm-note.md) | The same problem mapped to Zama's fhEVM access control. |
| [selective-disclosure/aztec-note.md](selective-disclosure/aztec-note.md) | The same problem mapped to Aztec's viewing keys and note delivery. |
| [eligibility-check/use-case.md](eligibility-check/use-case.md) | A use case: a trading venue confirms a user is of legal age and not in a restricted country, without seeing their documents. |
| [eligibility-check/contracts](eligibility-check/contracts) | Two small Compact contracts I wrote to compare circuit sizes, plus what I measured on Midnight's Preview network. |

## What I learned by trying it

- An age check with `>=` compiled to 44 rows (k=9). The same check with a precomputed true or false attribute compiled to 36 rows (k=6).
- Deploying the Hello World example on the public Preview network: wallet sync took about 4 minutes, deployment about 19 s and one call about 24 s. Wallet sync, not proving, was the longest wait.
- My test contracts trust the value the user supplies. A real version must check the issuer's signature inside the proof.

## Feedback

If something here is wrong or out of date, please open an issue. I would rather be corrected than stay wrong.
