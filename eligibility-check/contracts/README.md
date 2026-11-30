# Two small Compact contracts

I wrote these to see how a design choice changes circuit size. Both trust the value the user supplies, so they are **not** secure eligibility checks: a real version must verify the issuer's signature inside the proof.

| File | Check | Circuit size |
|---|---|---|
| `edad.compact` | The user's age is 18 or more (`>=`) | 44 rows, k=9 |
| `edad2.compact` | A precomputed "over 18" attribute is true (`==`) | 36 rows, k=6 |

*"Edad" is Spanish for "age".*

**Takeaway.** If the issuer includes a precomputed "over 18" attribute, the circuit gets smaller. The trade-off is flexibility, because the legal age differs by jurisdiction (18 vs 21).

## Deploying on Midnight's Preview network

I also deployed Midnight's Hello World example on the public Preview network from a MacBook (compact 0.36.0, proof server 9.0.1, midnight-js 5.0.0):

| Step | Time |
|---|---|
| Wallet sync | about 4 minutes |
| Contract deployment | about 19 s |
| One contract call | about 24 s |

Contract address on Preview: `71d60b91c905c4a1433cd885a7791dcfee61ac0a7fe28bcc5df6fe32d60234d5`

**Developer experience note.** Wallet sync, not proving, was the longest wait. Other friction points on the way: Docker must be running for the proof server, the wallet network (Preview vs Preprod) must match the script, and pasting a 24-word recovery phrase into the terminal is error-prone.
