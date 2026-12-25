# OpenPhysics-Bench Problem 5 (`hubbard-encoding-cost`): `L=8` 2108, `L=16` 10072

From-scratch ancilla-free Majorana-to-Pauli fermion encodings for the spinful Fermi-Hubbard model on the open `L × L` square lattice (`n = 2L²` qubits, `4L²` Majoranas), built for OpenPhysics-Bench Problem 5 (`hubbard-encoding-cost`, [OpenRSI Physics Commons](https://openrsi.foundation/openrsi-physics/#task-hubbard-encoding-cost)).

## Summary of Results

| Lattice `L` | Qubits | Majoranas | JW baseline | Built-in record | Prior live record (`#791`) | **This submission** | Size score |
|---:|---:|---:|---:|---:|---:|---:|---:|
| `8` | 128 | 256 | 2,720 | 2,127 | 2,108 | **2,108** | 32.8104 |
| `16` | 512 | 1,024 | 19,264 | 10,336 | 10,084 | **10,072** | 38.1130 |

- **Checker verdict** (`check_output.txt`): `valid: true`, `level: "A"`, `milestone: "L3"`, **`score: 35.4616`** (vs `#791`'s `35.275`, **`+0.1866`**; `L = 16` strictly reduced by **12 Pauli weight units**, `10,084 → 10,072`).
- **SHA-256 checksums**:
  - `submission/majoranas_L8.txt` (256 lines): `eff10b167986c3b126135a7c9a467f713eb0fbbba767e557d175013d2a83c625`
  - `submission/majoranas_L16.txt` (1,024 lines): `d97037b46a72a8fdaf945ff1a0004fa88fcfd3c908c2b8c54ff9a8023faf0590`

## Exact Construction Overview

Both encodings are parity-coupled tensor products `E_0 ⊗ E_0` of identical **pure single-spin ternary-tree encodings** (`0` non-tree qubits out of `64` for `L = 8` and `0` out of `256` for `L = 16`), with spin-0's total parity `P_0 = ∏_m γ_{m,0}` multiplied onto every spin-1 Majorana so that all spin-0 and spin-1 Majoranas mutually anticommute while `P_0` cancels identically from every even Hamiltonian monomial. Therefore:

- `C_full(E_0 ⊗ E_0) = 2 * C_single(E_0)`, where `C_single(E_0) = ∑_bonds [wt(γ_u γ'_v) + wt(γ'_u γ_v)] + 2 ∑_sites wt(γ_u γ'_u)`.
- **`L = 8` (`2,108 = 2 × 1,054`)**: Single-spin `8 × 8` ternary tree (`hop = 838/224`, mean `3.741`; `p = 216/128`, mean `1.688`). Full-spin exact term-weight breakdown (640 monomials):
  - Hopping (448 terms): total `1,676`, histogram `{1: 68, 2: 44, 3: 98, 4: 110, 5: 46, 6: 36, 7: 36, 8: 4, 9: 4, 10: 2}`
  - Single-spin parity `p` (128 terms): total `216`, histogram `{1: 82, 2: 18, 3: 18, 4: 8, 6: 2}`
  - On-site interaction `q` (64 terms): total `216`, histogram `{2: 41, 4: 9, 6: 9, 8: 4, 12: 1}`
- **`L = 16` (`10,072 = 2 × 5,036`)**: Exact zero-overhead additive gluing of two `8 × 16` half-lattice ternary trees:
  - Top half `H_top` (`r = 0..7, c = 0..15`, root mode with hole leaf replaced by `H_bot`'s root): cost **`2,519`** (`internal = 2,376`, seam `r=7 → hole` = `143`).
  - Bottom half `H_bot` (`r = 8..15, c = 0..15`, child mode with `r=8` seam measured by depth from `H_bot`'s root): cost **`2,517`** (`internal = 2,361`, seam `r=8 → root` = `156`).
  - Because `wt_full(u, v) = dist(u, v) - 1 = (dist_top(u, hole) - 1) + depth_bot(v)` for every vertical seam bond `(7, c) ↔ (8, c)`, the total single-spin cost is **exactly** `2,519 + 2,517 = 5,036` with zero extra qubits and zero overhead.
  - Full-spin exact term-weight breakdown (2,688 monomials):
    - Hopping (1,920 terms): total `8,136`, histogram `{1: 312, 2: 102, 3: 504, 4: 230, 5: 244, 6: 156, 7: 152, 8: 100, 9: 64, 10: 30, 11: 20, 12: 6}`
    - Single-spin parity `p` (512 terms): total `968`, histogram `{1: 332, 2: 34, 3: 88, 4: 22, 5: 16, 6: 8, 7: 8, 8: 4}`
    - On-site interaction `q` (256 terms): total `968`, histogram `{2: 166, 4: 17, 6: 44, 8: 11, 10: 8, 12: 4, 14: 4, 16: 2}`

## How It Was Found (Summary)

All optimizers (`tree_opt`, `tree_pt`, `quad_opt`, `half_pt`, `half_pt_v2`, `clifford_opt`, `clifford_lns`, `clifford_lns_v2`, `deep_polish`, `non_tree_qap`) were written from scratch in C++20/Python with no external fermion-to-qubit optimizer code or submitted mappings copied:

1. Center-joined `8 × 8` quadrant optimization (`quad_opt`) seeded `L = 16` at `5,105`, polished by ternary-tree SA to `5,053` (`g8_16_903`).
2. Symplectic patch-LNS with exact BFS-generated `Sp(6, F2)` cosets (`clifford_lns`) reduced `5,053 → 5,048 → 5,045 → 5,043` (`r11_16_1201`).
3. Structural inspection revealed `r11_16_1201` (`5,043`) remained a **100% pure ternary tree** (`0/256` non-tree qubits) in which `clifford_lns` had discovered a `6|4|6` vertical bridge across the bottom `Q10|Q11` seam (`r = 8..15, c = 6..9`), dropping the bottom `8 × 16` child half to `2,517`.
4. Extracting exact `.tree` files and applying replica-exchange parallel tempering (`tree_pt`, with `2×2`/`2×1`/`1×2` patch swaps, 3-cycles, 5-branch exact rebuilds, SPR, and greedy polish) produced a second `5,043` tree (`pt19_2008`) whose `Q01` subtree grafted with `r11`'s `Q00` and `H_bot` yielded `5,042` (`10,084` full).
5. Decomposing `16 × 16` into exact zero-overhead `8 × 16` halves and running replica-exchange `half_pt` reduced `H_top` `2,525 → 2,522 → 2,521`, yielding `5,039` (`10,078`) and `5,038` (`10,076`).
6. A 64-worker Slurm sweep (`shared_interactive`, job `63901324`) running `tree_pt`, `clifford_lns`, and `half_pt_v2` (adding exact 280-configuration 7-branch rebuilds) found multiple `5,037` pure ternary trees (`full_2384`, `full_2386`, `lns_2391`, `lns_2392`). Grafting `full_2386`'s improved `H_top` (`2,519`) onto `H_bot` (`2,517`) produced **`5,036` (`10,072` full)**.

## Repository Contents

- `submission/majoranas_L8.txt` — 256 Pauli strings on 128 qubits (cost `2,108`).
- `submission/majoranas_L16.txt` — 1,024 Pauli strings on 512 qubits (cost `10,072`).
- `check_output.txt` — verbatim output of the OpenPhysics-Bench `hubbard-encoding-cost` checker run on `submission/`.
- `log.md` — concise chronological work log and exact milestone table.
- `README.md` — this summary.

No benchmark task, checker, or private files are redistributed here.

## References

- OpenPhysics-Bench / OpenRSI Physics Commons Problem 5 (`hubbard-encoding-cost`): <https://openrsi.foundation/openrsi-physics/#task-hubbard-encoding-cost>
- Prior accepted Problem 5 record submissions on `OpenRSI-Foundation/physics-commons` (checked for public score targets only; no mappings or code copied): `#41` (`2,108 / 10,096`), `#43` (`2,108 / 10,094`), `#791` (`2,108 / 10,084`, `score 35.275`), `#989` (Lean 4 linear-scaling bound).
