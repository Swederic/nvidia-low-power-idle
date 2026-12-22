# Experimental record

## Provenance and methodology

This is a reconstruction of operator-reported measurements and selected terminal output from 22 December 2026 and preceding platform tests. It is not a continuous automated measurement trace. Power figures are approximate observations from an external AC power meter; meter model, sampling interval and uncertainty remain to be recorded. No randomized experiment or repeated statistical samples have been performed. Earlier test configurations are labeled separately.

## Platform history

Earlier B760 testing showed that deep package C-states were achievable without the discrete GPU. On 9 December, after setting the RTL8127 L1 ASPM control, a user log showed approximately 81–85% PC10 and 0.90–0.99 W package power. The PSU and GPU configurations subsequently changed; those absolute wall readings are not a directly comparable baseline.

On 16 December, a different GPU test (reported as RTX 5060 Ti in the earlier notes; confirm exact board before using this as cross-GPU evidence) with 620.70.10 open modules/GSP showed ~22 W / PC3 before and ~18 W / PC6 following PCIEPowerControl=0x30. Package power changed from ~3.1–3.7 W to ~0.9 W. This is historical supporting evidence only; the main case study is the RTX 4070 SUPER.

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
