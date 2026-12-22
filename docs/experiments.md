# Experimental record

## Provenance and methodology

This is a reconstruction of operator-reported measurements and selected terminal output from 22 December 2026 and preceding platform tests. It is not a continuous automated measurement trace. Power figures are approximate observations from an external AC power meter; meter model, sampling interval and uncertainty remain to be recorded. No randomized experiment or repeated statistical samples have been performed. Earlier test configurations are labeled separately.

## How we narrowed the problem down (December 2026)

The starting point was an unusually low **~9 W AC idle without the discrete GPU**, reported by the operator on the tuned B760 platform. Adding a GPU therefore still roughly doubles total system idle even after optimization. At 19–20 W with the model loaded, we are not claiming that the GPU has zero idle overhead: the system-level delta versus the no-GPU reference is about 10–11 W. The precise configurations and measurement intervals of the older no-GPU run have not been independently reconstructed; this is a useful context figure, not an isolated board-power measurement.

On 14–16 December the initial mystery was why a much older GTX 1070 could reach PC6 on the B760 while the RTX 5060 Ti 16 GB restricted the same platform to PC3. The experiment then moved to an RTX 3060 Ti, which supports both GSP and the fallback proprietary RM path. Holding the GPU fixed while altering the firmware setting and driver branch was pivotal.

| GPU | Driver / setting | Wall idle | Package state |
|---|---|---:|---|
| GTX 1070 (Pascal) | 580.196.07 proprietary | 21 W | PC6 86.8% |
| RTX 3060 Ti (Ampere) | 580.196.07 proprietary, GSP on, ReBAR off | 28 W | PC3 91.3% |
| RTX 3060 Ti | 580.196.07, GSP disabled | 22 W | PC6 86.9% |
| RTX 3060 Ti | 590.44.01, GSP disabled, no override | 28 W | PC3 ~88–90%; PC6 0% |
| RTX 3060 Ti | 590.44.01, GSP disabled, PCIEPowerControl=0x30 | 23 W | PC6 ~85% |
| RTX 3060 Ti | 620.70.10, GSP disabled, PCIEPowerControl=0x30 | ~22 W | PC6 |
| RTX 3060 Ti | 620.70.10, GSP enabled, PCIEPowerControl=0x30 | 22 W | PC6 ~84.5% |
| RTX 5060 Ti 16 GB (Blackwell) | 620.70.10 open, default | ~22 W | PC3 ~89–90% |
| RTX 5060 Ti 16 GB | 620.70.10 open, PCIEPowerControl=0x30 | ~18 W | PC6 ~86% |
| RTX 4070 SUPER (Ada) | 620.70.10 open, default | 25.7 W | PC3 |
| RTX 4070 SUPER | 620.70.10 open, PCIEPowerControl=0x30 | 18.5 W | PC6 |

Absolute figures are historical operator readings; PSU, RAM, other ASPM tuning, kernel and system load were not necessarily held constant across every row. The R590 test was reported with kernel 6.17. Compare within each paired test, not across GPUs as a board-power ranking.

**GSP was a clue, not the root cause.** Turning it off helped with R580 on the 3060 Ti, but no longer helped by itself in R590. Forcing the registry mask restored PC6 in R590 and R620, including with GSP enabled. The successful PC6 workaround therefore spans Ampere, Ada and Blackwell: RTX 3060 Ti, RTX 4070 SUPER and RTX 5060 Ti 16 GB. The GTX 1070 is an important unmodified comparison, not another demonstrated registry-override success.

The separate live-model suspend/resume result and post-resume inference tests in this report were performed on the RTX 4070 SUPER only. Do not extrapolate those results to the 3060 Ti or 5060 Ti without testing.

## What changed in NVIDIA's driver?

The version experiment narrowed the behavioral transition to the **R580 versus R590 branches**, specifically 580.196.07 versus 590.44.01 (the R590 beta released 2 December 2025). These are tested branch snapshots, not proof of the first chronological affected build; the R580 maintenance branch continued after R590 development began.

A comparison of NVIDIA's published open-kernel-module source at those exact tags reveals concrete supporting changes:

- The R580 BIF control header defines NV0080_CTRL_CMD_BIF_SET_ASPM_FEATURE (0x800104), a client ASPM feature override. In the R590 header this entire control definition is absent. The ASPM CYA update and GET_PCIE_POWER_CONTROL_MASK controls remain.
- The R590 kernel BIF implementation contains new PCIe power-control parsing and cache infrastructure compared with the inspected R580 file: _kbifParsePciePowerControl and kbifGetPciePowerControlValue_IMPL. It resolves chipset/GPU-specific or wildcard registry, UEFI and other inputs, including a legacy SBIOS cookie. This is a more elaborate policy mechanism, not merely a change in GSP defaults.
- The R590 generated BIF header defines the PCIEPOWERCONTROL bit field: bits 4–5 encode ASPM, while the lower four bits relate to RTD3 and related overrides. In that source layout 0x10 selects L0s, 0x20 selects L1, and 0x30 selects both. These values are decoded from source, not a supported public configuration contract. Writing 0x30 as a complete mask leaves those lower four bits clear; do not casually combine experimental overrides.
- The standard PCIe link registers already showed L1 enabled in the failed PC3 case. The internal policy change can therefore affect more than what a single LnkCtl snapshot tells us. It does not prove that the GPU actually enters L0s/L1, nor that the removed control alone is the cause.

### Source references

- [580.196.07 BIF control header (ASPM override present)](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/580.196.07/src/common/sdk/nvidia/inc/ctrl/ctrl0080/ctrl0080bif.h#L81-L103)
- [590.44.01 BIF control header (override absent)](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/590.44.01/src/common/sdk/nvidia/inc/ctrl/ctrl0080/ctrl0080bif.h)
- [580.196.07 kernel BIF implementation](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/580.196.07/src/nvidia/src/kernel/gpu/bif/kernel_bif.c)
- [590.44.01 PCIe power-control parser and cache](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/590.44.01/src/nvidia/src/kernel/gpu/bif/kernel_bif.c#L424-L575)
- [590.44.01 PCIEPOWERCONTROL bit-field definition](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/590.44.01/src/nvidia/generated/g_kernel_bif_nvoc.h#L181-L207)
- [NVIDIA 590.44.01 release highlights](https://www.nvidia.com/en-us/drivers/details/258750/)
- [NVIDIA R555 beta release highlights (GSP default change, May 2024)](https://www.nvidia.com/en-us/drivers/details/224751/)
- [NVIDIA kernel-module installation guide (R560 open-module default; Turing and later)](https://docs.nvidia.com/datacenter/tesla/driver-installation-guide/610/kernel-modules.html)

The R555 GSP default change predates the observed R580/R590 behavior and does not explain the controlled GSP-off result. The public R590 release highlights do not explicitly identify this PCIe policy change. The source differences and the A/B results provide a concrete lead for NVIDIA engineers, **not proof of an exact internal causal path or commit**. An ideal follow-up would test additional branch snapshots, use the same kernel and hardware, and ask NVIDIA how the legacy override and new mask interact on this platform.

Earlier B760 testing (9 December) reached approximately 81–85% PC10 and 0.90–0.99 W package power after RTL8127 L1 ASPM tuning without the discrete GPU. Other historical X99 tests with GTX 1080 and P104-100 also reached PC6 (~93.6%), supporting the observation that PCIe NVIDIA devices do not universally prevent deep package states.

## A/B experiment on RTX 4070 SUPER

| Intervention | Observed outcome |
|---|---|
| PC6 workaround active, before Strata | ~18.5 W |
| Strata loaded, model idle | ~27.5 W |
| Model unloaded | No meaningful recovery |
| Strata stopped | No meaningful recovery |
| nvidia_uvm unloaded, then reloaded | No meaningful recovery |
| nvidia_drm + nvidia_modeset removed | No meaningful recovery |
| Core nvidia module reloaded | Low idle restored; earlier tests sometimes took ~30 min to settle |
| RegistryDwords explicitly cleared | PC3; 25.7 W before model, ~33 W after |
| PCIEPowerControl=0x30 restored | Normal low idle returned |
| GPU reset with CT stopped | Low idle returned |
| Driver-level suspend/resume with model loaded | Lower idle, allocations retained; later inference succeeded |

The GPU startup involved a 23-token prompt and one generated token (0.1 s request); therefore the effect cannot be assigned uniquely to allocation versus inference.

The PC3/PC6 A/B test argues against the hypothesis that 0x30 alone creates the post-CUDA penalty. It does not show which internal component causes the penalty, and the sizes of the effects may interact.

## High-idle diagnostics

Extracted from the operator's terminal output while Strata was running:

~~~text
Runtime D3 status:          Disabled by default
Video Memory:               Active
Video Memory Self Refresh: Not Supported
Video Memory Off:          Supported

P8, 6.79 W, 11329 MiB, 210 MHz, 405 MHz, 0 %, Disabled
~~~

NVIDIA PCI device runtime_status was active. CPU package PC6 was ~75.29–82.03%, package PC8 and PC10 were zero, and package power ~0.92–1.37 W. CPU package temperature was 22–23 °C. Both GPU and root-port link controls showed ASPM L1 enabled. Idle link speed was 2.5 GT/s, width x16. Endpoint L1.1/L1.2 controls were disabled in the reported snapshot. This is not a measurement of actual link-state residency.

Before restoring the PC6 option, the driver reported an empty live RegistryDwords while modprobe -c still showed the option. Explicitly restoring the option resolved the PC3 regression.

## Suspend/resume trace

The procfs interface became available after explicitly loading the core module with UseKernelSuspendNotifiers=0 and PreserveVideoMemoryAllocations=1. The host was not put to sleep.

~~~text
real    0m40.432s
user    0m0.000s
sys     0m40.426s
~~~

Power during the operation: approximately 73 W for 45 seconds.

Post-operation nvidia-smi: P8, 4 W, 43 °C, 11,330 / 12,282 MiB allocated, 0% GPU utilization, Strata compute process still present. Host free output: 62 GiB total, 19 GiB used, 12 GiB free, 8.5 GiB shared, 39 GiB buff/cache, 43 GiB available, no swap. These are point-in-time measurements, not peak memory during the operation.

| Minutes after resume | AC wall power |
|---:|---:|
| 7 | 21.4 W |
| 12 | 21.1 W |
| 14 | 20.6 W |
| 16 | 20.2 W |
| 18 | 20.0 W |
| 20 | 20.1 W |
| 25 | 21.0 W |
| Later, after console closed | 19.6 W |
| Later, after browser closed | 19.7 W |

Do not infer that the console/browser caused the reduction; the idle signal was already cycling. A slow thermal or power-management transient is possible but unproven.

A subsequent short prompt took 7 s according to Strata, while wall-meter activity lasted around 20 s, initially reaching about 300 W. The wall power then returned to ~19 W. A long prompt returned 5,435 prefill tok/s and 120.5 decode tok/s; the wall meter showed approximately 200 W for 17 s, and six minutes afterward the system drew 20.0 W. The meter windows and engine timing are not aligned, so do not derive precise joules/token from these observations.

## Error evidence

An NVRM message in the collected dmesg excerpt:

~~~text
NVRM: nvCheckOkFailedNoLog: Check failed: Out of memory [NV_ERR_NO_MEMORY] (0x00000051) returned from _memdescAllocInternal(pMemDesc) @ mem_desc.c:1196
~~~

Timestamp 20:44:18 local time; post-resume nvidia-smi was at 20:47:22. The error is not proven to have occurred during the suspend cycle. Earlier, at driver initialization, ACPI reported AE_ALREADY_EXISTS in PEGP._DSM. No claim is made that either error explains the persistent idle condition.

## Follow-up protocol

1. Reproduce the 2 × 2 C-state/workload A/B matrix following a controlled boot or driver initialization. Keep BIOS, PSU, fans, disks, services, temperature and model constant.
2. Establish baseline after a sufficiently long settling period (at least ~30 minutes or until stable); use a meter and log time series rather than isolated samples.
3. Isolate CUDA context creation, VRAM allocation, and actual execution with a small independent test program; the Strata readiness probe confounds this.
4. Repeat the one-time suspend/resume test over several cold starts; compare no operation versus operation.
5. Check correctness using fixed prompts and deterministic settings where supported, then validate long-context requests, model reload, idle overnight, restart and sustained GPU use.
6. Measure post-resume C-states directly; the historical PC6 signature is verified before suspend but no new full post-resume turbostat trace is included yet.
7. Test a supported runtime management approach if NVIDIA offers one; do not assume direct suspend/resume is production-safe.
8. Record BIOS version, wall-meter type, driver versions, exact storage and RAM settings, ambient temperature, fan activity, and system background services.
