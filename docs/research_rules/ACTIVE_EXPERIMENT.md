# Active experiment

## M01 — paper/source audit (preliminary)
See [audit](../PAPER_SOURCE_AUDIT.md). Initial static evidence: pinned official upstream, G1 preset, algorithm and replay allocations, paper references. Do not confuse static findings with tested runtime.

## M02 — Source provenance and host feasibility (HOLD)
Objective: resolve publication-era code availability (tags/releases/history vs 90ad2f0da267cb8f3133051b8b9ad1299ae41e64); compare source differences and choose a frozen baseline with Owner. Audit setup scripts, lockfile, CUDA/Torch/Warp/MuJoCo compatibility, G1 XML/assets, robot DOF order, PD/actions, observation dimensions, rewards and curriculum, domain randomization, reset/termination semantics, actual push application, C51 projection and critic aggregation, batch sampling and update counts, symmetry, normalizer, timeout bootstrap, checkpoint/replay/RNG lineage. Verify licensed source and official policy path/bytes. Identify exact CLI flags from pinned source; do not execute train or install until separate GO. Owner host inventory read-only (OS, driver, GPU model/memory, disk, Python/uv); no process occupancy gate. Select isolated checkout and virtualenv, no writes to old PPO workspace.

Subsequent held plan:
M03 isolated dependency setup and import/CUDA qualification, no CPU training fallback.
M04 bounded MJWarp environment reset/step, then actor/critic finite update smoke and memory qualification. Candidate env ladder 512/1024/2048/4096, not authorized; predeclare budget, warmup, real replay allocation and resource stop; no repeated smoke if enough evidence.
M05 frozen source-faithful backend/hardware-scaled G1 baseline from scratch (flat sanity if required, mixed terrain target), budget and seed manifest locked before training.
M06 deterministic checkpoint evaluation and sim-to-sim MuJoCo; preserve exact observation/action mapping and normalizer.
M07 Push-Strong paper condition (1–3 s), compare normal push (5–10 s), actual exposure; separately approve.
M08 rough terrain and domain randomization assessment, if not already in M05/M07.
M09 same-environment matched PPO and/or FastTD3 if source supports it; compare sample efficiency and wall time with fair budgets; separate approval.
M10 mechanism-led off-policy extension; M11 ablation / independent holdout; M12 research report. No M10+ until baseline accepted.

Fidelity contract: label PAPER claim / PINNED SOURCE / SCALED / UNTESTED separately. The present README notes PPO mixed-terrain half-scale workaround; not an equal-terrain comparator unless harmonized in advance and labeled. Do not invent FastTD3 preset. 
