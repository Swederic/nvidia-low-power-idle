# Outreach drafts — review before posting

These drafts are not posted. Publish after merging the reviewed documentation. Avoid claiming this is a confirmed driver bug or a universal workaround.

## NVIDIA Developer Forums

**Title:** Persistent high P8 idle after CUDA initialization on RTX 4070 SUPER (Linux 620.70.10); driver suspend/resume restores low idle with allocations intact

I am investigating low idle power on a headless Proxmox server (Intel i5-13500, ASUS B760 DDR4, 64 GB RAM, RTX 4070 SUPER, kernel 7.0.14-35-pve, NVIDIA 620.70.10 open kernel module with GSP).

The host previously reached ~9 W without a discrete GPU; even the optimized ~19–20 W loaded idle is roughly twice that level.

The PC6 issue was narrowed from a GTX 1070/RTX 5060 Ti contrast to an RTX 3060 Ti driver-branch comparison: R580 reached PC6 with GSP disabled whereas 590.44.01 did not; PCIEPowerControl=0x30 recovered PC6 in R590 and R620 even with GSP enabled. The workaround also succeeded on the RTX 5060 Ti 16 GB and RTX 4070 SUPER. The open driver source shows removal of SET_ASPM_FEATURE and a new PCIe policy parser/cache in R590; my report links the exact source tags. Can NVIDIA clarify that policy transition and whether it explains this platform behavior?

There appear to be two distinguishable effects: with default registry settings I observe PC3 and 25.7 W at the wall before model load, ~33 W after. With PCIEPowerControl=0x30 I get PC6, ~18.5 W before and ~27.5 W after. The increase persists after stopping Strata, including after releasing VRAM. A core module reload or GPU reset with the workload stopped recovers low idle; reloading only UVM does not.

On 620.70.10, setting UseKernelSuspendNotifiers=0 and PreserveVideoMemoryAllocations=1 restored /proc/driver/nvidia/suspend. With my CUDA workload quiescent, a manual driver suspend/resume (without host suspend) reduced idle to ~19–20 W with 11,330 MiB still allocated. It took 40.4 seconds. Subsequent inference succeeded at essentially the previous performance (~120 tok/s decode, ~5.4k tok/s prefill) and wall power returned to ~19–20 W without another operation.

Has anyone identified the internal power-management state causing the persistent P8 increase? Is there a supported means of returning to the lower idle state without host sleep, GPU reset, or use of the system-suspend interface? What is the documented status of PCIEPowerControl=0x30 on this platform? I can provide a reproduction trace.

Full measurements, environment, commands, limitations and safety notes: https://github.com/Swederic/nvidia-low-power-idle

The workaround is experimental; I do not recommend running it with concurrent GPU work. An unrelated or possibly relevant NVRM allocation error appeared in the logs and is documented.

## Reddit — r/LocalLLaMA

**Title:** ~19–20 W whole-server idle with a 35B MoE loaded on a 12 GB RTX 4070 SUPER (Linux)

I have been tuning a headless i5-13500/B760 Proxmox box for local inference. With Qwen4-35B-A3B Compact in Strata (128k configured context), the default loaded-idle draw was ~33 W at the wall. A package C-state workaround got that to 27.5 W, but CUDA left the idle draw persistently high even after the engine exited.

A one-time experimental NVIDIA driver suspend/resume with the model loaded and GPU quiescent got idle down to ~19–20 W. The interesting bit: it returned to ~19–20 W after subsequent inference without repeating the operation, and still delivered ~120 tok/s decode and ~5,435 tok/s prefill on a 72k-token prompt.

Driver 620.70.10 (open module/GSP), RTX 4070 SUPER, 64 GB DDR4. For context the host previously idled at ~9 W without the GPU. The separate PC6 fix also worked on a 3060 Ti and 5060 Ti 16 GB; I narrowed the PC6 regression to the R580/R590 branch comparison and documented the source-level changes. This is a single-system result, not a general-purpose fix; suspend/resume took ~40 s and needs sufficient memory/backup space and no active requests. Long-term reproducibility still needs testing.

I documented the measurements and exact configuration here: https://github.com/Swederic/nvidia-low-power-idle

I'd be interested in reproductions with other GPUs, drivers and inference engines, especially whether P8 idle stays high after CUDA and whether a supported workaround exists.

## Reddit — r/Proxmox (optional)

**Title:** Reclaiming low idle power on a Proxmox host with a CUDA LXC and loaded 35B model

On my B760/i5-13500/4070 SUPER server, a package C-state adjustment plus a separate driver suspend/resume experiment reduced loaded-idle AC power from ~33 W to ~19–20 W. The model remained allocated and continued inference. Along the way I learned that reloading NVIDIA modules can change dynamic UVM major numbers, leaving stale device nodes even when nvidia-smi works; path-based LXC device mappings and node regeneration fixed my CUDA startup failure.

I'm sharing the experimental procedure, failure modes and limitations here: https://github.com/Swederic/nvidia-low-power-idle — not a recommended unattended production procedure. Would welcome other Proxmox reproductions.
