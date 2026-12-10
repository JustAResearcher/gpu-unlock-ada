# Two GeForce RTX 3090 (GA102, `10de:2204`) — revalidation on this branch

On 2026-12-10 two GeForce RTX 3090 (`10de:2204`, GA102) were unlocked through
the GA102 Booter path on a Debian 12 host with kernel `6.1.0-18-amd64` and
NVIDIA `620.70.10` (CUDA UMD 13.5), before the stock driver bound. The README
notes the legacy GA102 admission without revalidating every board on this
branch; this is a two-card revalidation on a newer kernel and a newer driver
than any report so far, and the first where the cold boot was performed
remotely through the BMC.

## Host and sequence

| Item | Value |
| --- | --- |
| GPUs | 2× RTX 3090 24 GiB, `0000:65:00.0` (primary, `console=tty0`) and `0000:ca:00.0`, 350 W cap each |
| Host | dual-socket Xeon Gold 6354, 251 GiB RAM, Debian 12, kernel `6.1.0-18-amd64` |
| Driver | NVIDIA `620.70.10`, CUDA UMD 13.5, nvcc 13.5 |
| Boot option | `gpu_unlock.targets=0000:65:00.0,0000:ca:00.0` in `GRUB_CMDLINE_LINUX_DEFAULT` |
| Cold boot | `ipmitool chassis power off` → ~30 s → `ipmitool chassis power on`, in-band via `/dev/ipmi0`; the operator was not next to the machine |
| Build | `make inputs && make assets && make deb` with the re-pinned Arch-archive input (issue #145 / PR #151: the CachyOS pool 404s); DKMS built `gpu_unlock.ko` against `6.1.0-18-amd64`; 33 host tests passed |

Both cards were selected by one `gpu_unlock.targets=` entry and unlocked in
the same initramfs transaction, before `nvidia` loaded. The kernel log shows
the full ROM-chain/FWSEC parse per card and then:

```
pci 0000:65:00.0: gpu_unlock: unlocked
pci 0000:ca:00.0: gpu_unlock: unlocked
```

No NVRM Xid for the rest of the session; `nvidia-smi` healthy on both cards.

## Rate getter

`tools/read_sm_rates.py` (multi-GPU host selection patched in this branch) on
the primary GPU:

| Field | Value |
| --- | ---: |
| FMLA32 | 0 (full) |
| IMLA4 | 0 (full) |
| IMLA0–3, FMLA16, DP, FFMA | 0 (full) |

The stock-side readback was not captured on this host before the unlock; the
GA107 report documents the same getter flipping FMLA32/IMLA4 half→full through
the GA102 Booter path. Reading the *second* card's getter failed with
`NV_ERR_INSUFFICIENT_PERMISSIONS (0x1b)` on the device alloc — the RM ctrl
path here still resolves one device instance cleanly (the tool's original
docstring anticipated this ambiguity); the patch makes the selection explicit
and the failure loud instead of silently reporting the other card's rates.

## Matched measurements

Same card (GPU0), same kernel/driver, same cubin (`tensor_modes_issue` built
for `sm_86`, cubin SHA-256 `3aef70d62ae92cb27b9acc64e4d555015a454e3e917b5ad3cadc2c9c747afda5`),
same 350 W cap, driver runner with 20,000 iterations × 3 and all 270,336
output cells checked per mode — 0 mismatches in both states:

| Mode | Stock best | Unlocked best | Change |
| --- | ---: | ---: | --- |
| FP16 → FP32 accumulate | 79.2 TOP/s | **140.4 TOP/s** | 1.77× |
| TF32 → FP32 accumulate | 40.8 TOP/s | **79.6 TOP/s** | 1.95× |
| Unsigned INT4 → INT32 | 644.6 TOP/s | 635.9 TOP/s | ≈ unchanged |

Clock caveat, stated up front: the stock run's first two reps measured
70.5 TOP/s (clock ramp) and the 79.2 best came from the third rep, while the
unlocked reps were flat at 140.4 TOP/s. Steady-state against steady-state
therefore lands at ≈2.0×, matching the published AD102-family behaviour; the
1.77× figure is best-against-best including the ramp.

## Application workload note

The host serves llama.cpp (`b1-f7c9e79`) Qwen4-35B-A3B GGUF (Q8_0, Engram
`per_layer_token_embd` table on CPU) across both cards. Generation and
prefill throughput were unchanged by the unlock within run-to-run noise
(102–114 tok/s decode, ~5.0–5.1K tok/s full prefill at 6–7K-token prompts,
before and after). The source-level reason: Q8_0 matmuls dispatch to MMQ (the
dp4a integer path) on `sm_86`, and decode uses `mmvq`; only flash attention
(`fattn-mma-f16`, FP32-accumulate mma) consumes the unlocked rate, and its
share is small at these context lengths. This matches the modified-48 GB
4090 evidence ("a quantized mixture-of-experts serving workload showed no
gain"). The unlock costs nothing at runtime and stays in place for FP16/BF16
dense GEMM workloads and attention-heavy ultra-long contexts.

## Not yet done

- warm-reboot persistence on this board (WPR2 retention); the first activation
  was a BMC cold boot. A later `reboot` that the module skips can be redone by
  power-cycling or by the live FLR procedure (both cards advertise
  `FLReset+`).
- an extended stability soak and training workloads;
- the second card's getter readback (see above) and other GA102 boards
  (`10de:2203/2205/…`), which this report does not exercise.