# RTX 4060 Laptop GPU 10de:28a0 matched cold-boot evidence (MSI Cyborg 15 A12VF)

Second-card, **matched stock vs. unlocked** true cold-boot reproduction on an
MSI Cyborg 15 A12VF (RTX 4060 Laptop GPU `10de:28a0`, AD107, 8 GB, VBIOS
`95.07.16.00.E6`, 65 W default / 75 W max), Linux Mint 22.3, kernel
`6.17.0-42-generic`, stock NVIDIA driver `620.73.04`.

Both stock (`gpu_unlock.targets=none gpu_unlock.ad107_experimental=0`) and
unlocked (`gpu_unlock.targets=0000:01:00.0 gpu_unlock.ad107_experimental=1`)
runs used the **exact same compiled binaries** verified by SHA-256 on the same
host, kernel, and driver:

- `sm-rates-stock.json` / `sm-rates-unlocked.json`: read-only
  `tools/read_sm_rates.py` (`fmla32`, `imla2`, `imla4` transition `1` -> `0`;
  GPU UUID replaced with `GPU-UUID-OMITTED`).
- `tensor-modes-stock.json` / `tensor-modes-unlocked.json`: unedited stdout from
  `diagnostics/bench/tensor_modes_driver_runner.py` (`--expect-power-limit N/A`,
  20,000 iters x 3 reps, 0 mismatches / 270,336 cells; UUID replaced).
  - `f16_f32`: **24.92 -> 48.39 Top/s (1.94x)**
  - `tf32`: **12.46 -> 24.62 Top/s (1.98x)**
  - `u4_s32` (control): **198.29 -> 196.65 Top/s (0.99x, unchanged)**
- `validate-gemm-stock.txt` / `validate-gemm-unlocked.txt`: unedited stdout from
  `validate_gemm.cu` — all 6 seeded FP16/BF16 cases `failures=0, max_abs=0` in
  both states.
- `gemm-bench-stock.jsonl` / `gemm-bench-unlocked.jsonl`: matched cuBLAS GEMM
  runs (`1024^3` and `4096^3`, `failures=0`; `8192^3` OOMs on 8 GB VRAM with
  desktop active):
  - FP16/FP32 1024^3 median: **14.88 -> 27.56 TF/s (+85.2%)**
  - BF16/FP32 1024^3 median: **14.89 -> 27.56 TF/s (+85.1%)**
  - FP16/FP32 4096^3 median: **23.60 -> 42.74 TF/s (+81.1%)** (best 44.01)
  - BF16/FP32 4096^3 median: **23.52 -> 43.79 TF/s (+86.2%)** (best 44.96)
- `transaction-excerpt.txt`: sanitized cold-boot kernel log (`entry: ss0=0x0
  ss1=0x0 wpr2_hi=0x0` -> `full=0` to `full=1` -> FLR -> `gpu_unlock: unlocked`
  -> `nvidia-drm`; zero `NVRM: Xid` errors).
- `SHA256SUMS`: covers every other file in this directory.
