# Work Log — OpenPhysics-Bench Problem 5 (`hubbard-encoding-cost`)

All work performed from scratch without copying any prior submission's mappings or external fermion-to-qubit optimizer code.

## Live Record Audit
- Audited `OpenRSI-Foundation/physics-commons` (`--state all`, `[Problem 5]`):
  - `#41` (accepted): `L=8: 2108`, `L=16: 10096`
  - `#43` (accepted): `L=8: 2108`, `L=16: 10094`
  - `#791` (accepted; reviews `#1415`, `#2662`): `L=8: 2108`, `L=16: 10084`, checker score **`35.275`** (`32.8104` / `37.7397`)
  - `#989` (accepted): Lean 4 linear-scaling proof matching `2108` / `10084`
  - Lower bounds: `#135`, `#194` (`1588 / 7028`), `#294` (`1616 / 7104`)

## `L = 16` Single-Spin Progression (Full Cost = `2 × Single`)

| Stage / Run ID | Method | Single-spin `L=16` | Full `L=16` | Notes |
|---|---|---:|---:|---|
| `gc16` initial | 4× `8×8` center-glued (`quad_opt`) | 5,105 | 10,210 | `qt_r2` (root) + 3× `qt_c4` (child) |
| `gc16_opt` | `tree_opt_v3` (120 s) | 5,054 | 10,108 | `seed=801` |
| `g8_16_903` | `tree_opt_v3` (600 s) | 5,053 | 10,106 | `seed=903`, `ils_iters=6` |
| `r9_16_951` | `clifford_lns` (`Sp(6, F2)` + patch LNS) | 5,048 | 10,096 | `iters=8370` |
| `r10_16_1118` | `clifford_lns` | 5,045 | 10,090 | `iters=5370` |
| `r11_16_1201` | `clifford_lns` | 5,043 | 10,086 | `iters=10185`; formed `6\|4\|6` bridge on bottom `Q10\|Q11` (`c=6..9`) |
| `r17_1805` → `pt19_2008` | `clifford_lns_v2` → `tree_pt` (`R=10`, 376 ep) | 5,043 | 10,086 | Discovered improved `Q01` subtree (`1275`) |
| `graft_5042` | `Q00(r11) + Q01(pt19_2008) + H_bot(r11)` | 5,042 | 10,084 | `top=2525 + bot=2517`; tied `#791` (`score 35.275`) |
| `h20_top_2102` + `h_bot_r11` | `half_pt` (`8×16`, `mode=1`, `R=12`, 300 s) | 5,039 | 10,078 | `top: 2525 → 2522` (36.8 s, `ep=155`); `score 35.3683` |
| `r21_top_2202` + `h_bot_r11` | `half_pt` (`8×16`, `mode=1`, `R=12`, 600 s) | 5,038 | 10,076 | `top: 2522 → 2521` (494.7 s, `ep=619`); `score 35.3994` |
| `r22/full_2384`, `full_2386`, `lns_2391`, `lns_2392` | Slurm job `63901324` (`64` physical cores, 24 min) | 5,037 | 10,074 | All pure ternary trees (`0/256` non-tree qubits); `full_2386`: `top=2519, bot=2518`; `score 35.4305` |
| **`best_5036`** | Exact graft `H_top(full_2386) + H_bot(h_bot_r11)` | **5,036** | **10,072** | `top=2519 + bot=2517`; **`score 35.4616` (`-12` vs `#791`)** |

## Key Structural Observations
- Inspecting `r11_16_1201` (`5,043`), `r12_16_1307` (`5,044`), `r17_1805` (`5,045`), `full_2384` (`5,037`), `full_2386` (`5,037`), and `lns_2391` (`5,037`) showed `0/256` non-tree qubits in every case — all improvements occurred strictly inside pure ternary trees.
- In `half_pt` (`8 × 16`, `mode=0` child, `seam=top`), two completely distinct wavefront geometries converged independently to `2,517`:
  - `h_bot_r11`: vertical `6|4|6` bridge (`internal=2361, seam=156`).
  - `r22/bot_f_2362` (fresh from bisection, `half_pt_v2` with exact 280-config 7-branch rebuilds): symmetric center-bridged `2`-row wavefront (`internal=2372, seam=145`).
- `L = 8` (`2,108 = 2 × 1,054`, `v3_8_303`) remained at `1,054` across `tree_pt`, `clifford_lns`, `deep_polish`, and `half_pt_v2` (`4 × 8` `mode=0` reached `527 = 1054 / 2`).
- `clifford_lns` and `clifford_lns_v2` in `full` mode on `full8_2108` and `full16_10076` did not find cross-spin reductions below `2 * C_single`.
- Note on `half_pt_v2`: during Slurm job `63901324`, `mode=0` workers completed cleanly with zero cost drift (verified by exact recomputation), while `mode=1` workers aborted at final drift check due to a 1-line undo bug (`raw_swap_leaves(hole_leaf, lf)` mutating `hole_leaf` before undo). Those drifted `mode=1` outputs were discarded and never used; `best_5036` uses only `full_2386` (from `tree_pt`) and `h_bot_r11` (from `r11_16_1201`), verified exact by the official checker. The `mode=1` bug was subsequently fixed and smoke-tested with zero drift.

## Final Verification
- Ran unmodified OpenPhysics-Bench `hubbard-encoding-cost` checker on `submission/` (`check_output.txt`):
  - `L=8`: valid, total Pauli weight `2108` (size score `32.8104`)
  - `L=16`: valid, total Pauli weight `10072` (size score `38.1130`)
  - Combined: `valid: true`, `level: "A"`, `milestone: "L3"`, `score: 35.4616`
- Independent verification confirmed `0/64` (`L=8`) and `0/256` (`L=16`) single-spin non-tree qubits, exact term counts (`640` and `2,688`), and exact weight histograms reported in `README.md`.
- Compute note: early exploration ran sequentially in small batches before transitioning strictly to dedicated Slurm CPU nodes (`128` logical / `64` physical cores, job `63901324`).
