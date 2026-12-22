# Low-power idle on headless NVIDIA GPU servers (Linux)

**Experimental case study, 22 December 2026 — not an official NVIDIA fix.**

A Proxmox server with an Intel Core i5-13500 and a GeForce RTX 4070 SUPER was able to idle at approximately **19–20 W at the wall with a 35B-class MoE language model still loaded**. It had previously drawn approximately 33 W in the comparable loaded-idle state without the package C-state workaround.

Two separate interventions were needed:

1. Set the NVIDIA driver's registry option PCIEPowerControl=0x30 to allow the Intel CPU package to reach PC6 on this particular platform.
2. With the model already loaded, perform a driver-level suspend/resume through the NVIDIA procfs interface. This reduced the persistent post-CUDA idle power without unloading the model.

Crucially, a subsequent short inference and a long-context inference completed successfully. The system returned to ~19–20 W without another suspend/resume. This is a promising initial observation, not yet proof that the effect survives every workload, reboot, driver update or model reload.

## Results at a glance

The tuned server had previously reached approximately **9 W at the wall with no discrete GPU**. Even the optimized 19–20 W loaded idle therefore represents roughly twice the no-GPU system consumption. This baseline is historical, not a controlled GPU-only power measurement.

All power figures below refer to the **entire server at the AC outlet**, not GPU board power. Approximate manually observed values; these are not synchronized laboratory averages.

| Configuration | Before model load | Model loaded, idle |
|---|---:|---:|
| Default registry settings, PC3 | 25.7 W | ~33 W |
| PCIEPowerControl=0x30, PC6 | 18.5 W | 27.5 W |
| PC6 workaround + driver suspend/resume | — | 19–21 W |
| After subsequent inference | — | ~19 W, then 20 W six minutes after long test |

The PC6 option saves roughly 5.5–7.2 W when comparing the corresponding states. The additional persistent loaded-idle increase occurs **with and without** that option, suggesting two distinguishable effects.

The best observed loaded-idle value was approximately 19 W. Compared with 33 W, this is about 42% lower; at 20 W it is approximately 39% lower. A more conservative description is **about 40% lower**.

| Long prompt (72,561 tokens) | Before suspend/resume | After suspend/resume |
|---|---:|---:|
| Prefill | 5,593 tok/s | 5,435 tok/s |
| Decode | 120.3 tok/s | 120.5 tok/s |

The benchmark uses Qwen4-35B-A3B Compact in Strata, a configured 131,072-token context, INT8 KV cache and MTP drafting. The rates are Strata-reported, not an independently timed token-count benchmark. The observed performance differences are small; no formal equivalence or output-correctness test has been done.

## Test environment

| Component | Configuration |
|---|---|
| Motherboard | ASUS PRIME B760-PLUS D4 |
| CPU | Intel Core i5-13500, 6 P-cores + 8 E-cores, 20 threads |
| Memory | 64 GB DDR4-3200, 4 × 16 GB Kingston; XMP 3200 reported earlier |
| GPU | NVIDIA GeForce RTX 4070 SUPER, 12 GB |
| PSU | Corsair RM850x (2021), reported in preceding hardware tests |
| Storage | NVMe/ZFS; read throughput around 3.2 GB/s observed in inference tests |
| OS | Debian-based Proxmox VE; test kernel 7.0.14-35-pve |
| NVIDIA driver | 620.70.10, open kernel module; GSP enabled |
| CUDA | NVIDIA-SMI reports CUDA UMD 13.5 |
| Container | Unprivileged Debian LXC (CT 100); 20 cores, 60 GiB memory configured |
| Strata | Release 0.2.37 discussed; installed terminal and q4_lite CUDA engine reported version 0.1.89 |
| Display | Headless; NVIDIA display inactive; persistence mode disabled |

BIOS version, power-meter model, exact idle background-service inventory and full PCIe tuning history still need to be recorded. Prior runs used other configurations; do not compare their absolute power without accounting for changes.

## 1. Diagnose the two effects

Measure the server at the wall and use the Linux host (not the container):

~~~bash
turbostat --quiet --Summary --interval 5
grep -E 'RegistryDwords|Suspend|Preserve|Firmware|DynamicPower' /proc/driver/nvidia/params
cat /proc/driver/nvidia/version
cat /proc/driver/nvidia/gpus/0000:01:00.0/power
lspci -vv -s 00:01.0
lspci -vv -s 01:00.0
nvidia-smi --query-gpu=pstate,power.draw,memory.used,clocks.gr,clocks.mem,utilization.gpu,persistence_mode --format=csv
~~~

Adjust PCI addresses for your hardware. Do not run continuous GPU telemetry when establishing the lowest idle power: monitoring can perturb the measurement. Record intervals and let temperature/power settle.

In the loaded high-idle PC6 case, turbostat showed around 75–82% PC6, zero PC8/PC10 and roughly 0.92–1.37 W CPU package power. GPU telemetry showed P8, 6.79 W, 210/405 MHz, 0% utilization and 11,329 MiB memory used. Runtime D3 was reported disabled by default; this result does **not** rely on RTD3.

The lower idle was not explained by ASPM L1 configuration alone. L1 was enabled at both endpoints even in the PC3 case; PCIe link speed at idle was 2.5 GT/s and width x16 in the observed comparison. GPU board telemetry and CPU package telemetry do not account for every component of wall consumption.

## 2. Package C-state workaround

On this machine, the following module option enabled PC6 with GSP:

~~~ini
options nvidia NVreg_RegistryDwords="PCIEPowerControl=0x30"
~~~

**Important:** the PC6 workaround is verified on RTX 3060 Ti (Ampere), RTX 4070 SUPER (Ada) and RTX 5060 Ti 16 GB (Blackwell) on the B760 platform. The live-model suspend/resume is verified only on the 4070 SUPER. The open driver source defines bits 4–5 of the R590 PCIEPowerControl mask as L0s/L1 policy; 0x30 selects both. This is not a documented universal user setting or a proof of the underlying cause. Do not overwrite any other registry options that your setup requires. Read the [reproduction and recovery guide](docs/reproduction.md) before changing kernel modules.

### Why R590 is an important clue

The original comparison was GTX 1070 reaching PC6 while RTX 5060 Ti remained in PC3. An RTX 3060 Ti let us compare driver branches with and without GSP: R580 reached PC6 with GSP disabled; 590.44.01 remained in PC3 even with GSP disabled. The 0x30 override then restored PC6 on R590 and R620, including with GSP enabled. GSP was a useful diagnostic clue, not the root cause.

The published R580/R590 kernel source shows removal of the client SET_ASPM_FEATURE control and addition of a PCIe power-control policy parser/cache in the R590 BIF implementation. The exact causal chain is not established, but the source-level differences and controlled tests give NVIDIA a specific lead. See the [detailed history, cross-GPU measurements and versioned source links](docs/experiments.md#how-we-narrowed-the-problem-down-december-2026).

Always verify the *loaded* value:

~~~bash
grep RegistryDwords /proc/driver/nvidia/params
modprobe -c | grep -E '^options nvidia '
~~~

The modprobe configuration and loaded module can differ. This happened during the A/B experiment: the configuration file still contained 0x30, but the live registry string was empty.

## 3. Persistent high idle after CUDA initialization

With PC6 active, launching Strata increased idle from ~18.5 W to ~27.5 W. Without the workaround PC3 idle increased from 25.7 W to ~33 W. The increase persisted after unloading the model and stopping Strata. The application performs an automatic one-token readiness request during startup, so the exact trigger (CUDA initialization, allocations, warmup execution or something else) has not been isolated.

Releasing/reloading only nvidia_uvm and removing nvidia_drm/nvidia_modeset did not recover the low idle. Reloading the core NVIDIA module did. A GPU reset with the workload stopped also recovered low idle, without a full module reload.

**Do not reset a GPU carrying a live CUDA workload.** GPU reset is a diagnostic/recovery path, not the method used to preserve the loaded model.

## 4. Driver suspend/resume with live allocations

The actual working module parameters were:

~~~ini
options nvidia NVreg_RegistryDwords="PCIEPowerControl=0x30" NVreg_UseKernelSuspendNotifiers=0 NVreg_PreserveVideoMemoryAllocations=1
~~~

On driver 620.70.10 the initial active value of UseKernelSuspendNotifiers was 1 and /proc/driver/nvidia/suspend did not exist. Explicitly switching to 0 with PreserveVideoMemoryAllocations=1 restored that interface.

This is an experimental use of the NVIDIA system-suspend interface **without suspending the host**. It is not a generally supported runtime power-management API. It can disrupt workloads, lose GPU state, or fail. Use a disposable test workload and a maintenance window, ensure sufficient backup storage, block all incoming requests and other GPU activity, and have a recovery path. See the [detailed guide](docs/reproduction.md).

Once the model is loaded, its startup test has completed and the server is quiescent, the command tested on the host was:

~~~bash
time (
  echo suspend > /proc/driver/nvidia/suspend &&
  echo resume > /proc/driver/nvidia/suspend
)
~~~

Observed duration: 40.432 seconds. Wall power was around 73 W for approximately 45 seconds. The driver reported 11,330 MiB GPU memory still allocated after resume and P8/4 W board telemetry. Power gradually declined to ~20 W; a subsequent 7-second short request and a long-context request both ran successfully. No additional suspend/resume was required in these initial tests.

Do not automate this on a short timer: the transition is expensive and may interfere with requests. First test whether a **single operation per engine startup** suffices. That is a hypothesis supported by the initial successful post-resume inference tests, not a fully validated policy.

## 5. Results, follow-up and scope

- [Experiment log and raw observations](docs/experiments.md)
- [Step-by-step reproduction and LXC recovery](docs/reproduction.md)
- [Strata configuration, memory behavior and benchmark controls](docs/strata.md)
- [Machine-readable measurements](data/measurements.csv)
- [Draft NVIDIA Developer Forums and Reddit posts](docs/outreach.md)

### What remains unknown

- Which NVIDIA internal state causes the persistent high idle, and why suspend/resume or reset clears it.
- Whether the PC6 option affects the same internal mechanism. High idle also occurred without it.
- Whether one suspend/resume suffices after every boot, model load, long-running workload or driver version.
- Whether a native driver fix or supported runtime-power knob can achieve the same outcome.
- Whether results reproduce with other CUDA applications, hardware, driver series, platforms, or Windows.
- Whether actual AI output quality is unaffected; only successful execution and performance have been tested so far.
- An NVRM out-of-memory message and earlier ACPI _DSM AE_ALREADY_EXISTS error were observed in the kernel log. Their connection to the experiments is not established; investigate rather than treating them as benign.

### Related resources

- [NVIDIA Linux driver power management documentation (older driver version; procfs mechanism and VRAM backup requirements)](https://download.nvidia.com/XFree86/Linux-x86_64/460.56/README/powermanagement.html)
- [NVIDIA-SMI documentation (GPU reset restrictions)](https://docs.nvidia.com/deploy/nvidia-smi/index.html)
- [Strata](https://github.com/Niko1221/Strata) and [issue #7178: GPU stays out of idle](https://github.com/Niko1221/Strata/issues/7178). This independent report describes a similar persistent P8 idle-power increase on different hardware.
- [Strata 0.2.37 release](https://github.com/Niko1221/Strata/releases/tag/v0.2.37)

Please share reproducible results, including unsuccessful attempts. Include kernel and driver versions, measured AC power, GPU telemetry, C-state residency, and exact loaded module parameters. Avoid posting private API keys, host network details or full unredacted logs.
