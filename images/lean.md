| | **Lean 4 + Aeneas** | **Dafny** | **TLA+ / TLC** | **Veil** | **Property tests + simulation** |
|---|---|---|---|---|---|
| What it checks | Any theorem about real Rust (functional correctness, no-panic) | Pre/postconditions of code written in Dafny | Distributed/concurrent *designs* | Protocol models: model check, then SMT proofs | Real code, sampled behaviours |
| Link to your shipped code | **Machine-checked** for the functions you prove (extracted from the Rust) | Compile Dafny → Go/Java/…, *or* hand-translate (what I did) | None (model only) | None directly (can be linked in Lean) | The code itself |
| Automation | Low-medium: write invariants, tactics (`step*`, `grind`), AI helps | **High**: SMT discharges most obligations | Push-button model checking | High for first-order protocols | Push-button |
| Expressiveness | **Highest** (full dependent type theory) | Good; hits SMT limits, sometimes needs `assert`/lemma hints | Temporal logic; finite instances in TLC | Decidable fragments; Lean escape hatch | n/a |
| Concurrency/time | Hard in Aeneas's sequential model | Poor | **Best** (it is the point) | Good | Good with turmoil/Shuttle |
| Trusted base | Lean kernel, Aeneas/Charon, spec correctness | Dafny verifier + Boogie + Z3 + compiler | TLC/TLAPS and model fidelity | Lean kernel (+ cvc5 unless reconstructed) | The tests |
| Learning curve | Steepest | Gentlest | Moderate | Moderate | Gentle |
| Failure feedback | Unsolved-goal state | Counterexample hints | Error trace | Error trace / CTI | Failing seed |
| Best for | Core algorithms you must get right | Everyday verified components | Design review before coding | Protocols, with a proof path | Everything, as the safety net |
