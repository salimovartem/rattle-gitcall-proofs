# Rattle in Corezoid Git Call: code with hand-written proofs

Examples of [Rattle](https://github.com/anthropics/rattle) code for the
**Git Call** node of [Corezoid](https://corezoid.com), with contracts whose
proofs need more than the automatic tactic. These proofs live in `specs/` and
`proofs/` beside `usercode.rt`. Inline code can't have such files, so the node
builds this code from the Git repository.

> Rattle in Git Call is an alpha. Use it for experiments, not for production
> processes. See [the Git Call documentation](https://github.com/corezoid/corezoid-doc/tree/main/gitcall-rattle).

## `installments`: an installment plan

Splits a total into `count` payments. Input: `{"total": 10000, "count": 3}`.
Output: the same data, plus `"schedule": [3334, 3333, 3333]`.

The build proves three promises of `installments(total, n)`:

| Contract | Meaning |
|---|---|
| `count { length result ≡ n }` | There are exactly `n` payments |
| `exact { specs.sum result ≡ total }` | They add up to the total, to the cent |
| `fair { specs.fair (total / n) result }` | Each payment is `total / n` or one cent more |

`#[total]` adds that the function never panics and always ends, so `base + 1`
and `i += 1` are proved not to overflow.

| File | What it holds |
|---|---|
| [`installments/usercode.rt`](installments/usercode.rt) | The code, its contracts and the Git Call handler |
| [`installments/specs/Lib.antt`](installments/specs/Lib.antt) | `sum` and `fair`, which the contracts use |
| [`installments/proofs/Invariants.antt`](installments/proofs/Invariants.antt) | The loop invariant and the measure that proves the loop ends |
| [`installments/proofs/Lib.antt`](installments/proofs/Lib.antt) | Two lemmas, proved by induction, and the tactic's rule set |

### Setting up the node

1. Add a **Git Call** node and select **Rattle (Alpha)**.
2. Select the Git repository mode. Repository:
   `https://github.com/salimovartem/rattle-gitcall-proofs.git`, branch `main`,
   path `installments`.
3. Build. The log ends with `proofs: CHECKED`.

To see a proof fail, change `parts.push(base + 1)` to `parts.push(base + 2)`
in your copy and build again. The build stops at the goal that no longer holds.
