# Reproduction, safety and recovery

This is a record of what worked on one headless server. It is not an installation script and is not recommended as a fleet-wide or unattended workaround. Use a maintenance window. Commands are Linux host commands unless explicitly stated otherwise. Adapt CT ID, GPU PCI address, paths and driver configuration to your environment.

## A. Preconditions and baseline

- Back up any existing NVIDIA modprobe configuration. Do not discard other registry keys or kernel options.
- Check whether other VMs, LXC containers, graphics sessions or services use the GPU. Do not reset or unload it while clients are running.
- Record current wall power, module parameters, package C-state residency, NVIDIA GPU telemetry and PCIe link configuration (see README).
- Have local/remote console access and a recovery plan, including reboot if the GPU becomes unusable.
- Do not expose host procfs writes or grant broader privileges to unprivileged containers.

## B. Configure the driver

The tested server loaded only nvidia and nvidia_uvm. The following **example** reproduces the tested parameters. Perform this only after stopping all GPU clients; on this machine that included CT 100.

~~~bash
pct stop 100
# Verify no CUDA or graphics clients remain before proceeding.
lsmod | grep nvidia
nvidia-smi
~~~

Unload only modules actually in use and their dependents, without forcing. For the tested headless configuration:

~~~bash
modprobe -r nvidia_uvm nvidia
modprobe nvidia \
  NVreg_RegistryDwords="PCIEPowerControl=0x30" \
  NVreg_UseKernelSuspendNotifiers=0 \
  NVreg_PreserveVideoMemoryAllocations=1
modprobe nvidia_uvm
~~~

If DRM/modeset or other dependencies are present, stop their clients and unload them first. If any command fails, stop and inspect before continuing. On a display system this can disrupt the GUI.

Verify the live values:

~~~bash
grep -E 'RegistryDwords|SuspendNotifiers|PreserveVideo|TemporaryFile' /proc/driver/nvidia/params
ls -l /proc/driver/nvidia/suspend
~~~

Expected on the tested driver: RegistryDwords contains PCIEPowerControl=0x30, UseKernelSuspendNotifiers=0, PreserveVideoMemoryAllocations=1, and the procfs suspend node exists.

To persist **after** confirming repeated successful experiments, merge the option line into an appropriate /etc/modprobe.d/ configuration rather than duplicate existing options. Check whether your system loads NVIDIA modules from an initramfs and update it if required by your distro. Test after reboot. Persistent boot-time behavior has not yet been validated in this case study.

Changing suspend notifiers may also affect ordinary system suspend/hibernate hooks. Review distro-specific NVIDIA systemd integration before using real host sleep. Do not assume the previous notifier arrangement still works.

## C. LXC device node recovery

A core module reload changed UVM's dynamically assigned major number from 507 to 508. Existing /dev/nvidia-uvm and /dev/nvidia-uvm-tools in both host and CT retained 507. NVIDIA-SMI continued to work but Strata could not allocate pinned embedding memory (970 MiB).

Compare:

~~~bash
ls -l /dev/nvidia*
grep nvidia /proc/devices
~~~

On the host, with all clients stopped, the following regenerated the stale UVM nodes:

~~~bash
rm -f /dev/nvidia-uvm /dev/nvidia-uvm-tools
nvidia-modprobe -u -c=0
ls -l /dev/nvidia*
grep nvidia /proc/devices
~~~

Check both host and CT values; 508 was only the observed value, not a permanent device number. Also check nvidia-caps nodes if needed by your workload; they were observed to shift from major 510 to 511. Use the distribution's NVIDIA device provisioning mechanisms if the above is unavailable. Do not remove arbitrary devices or change permissions broadly.

The tested Proxmox configuration used path-based passthrough entries (not hardcoded dynamic major numbers):

~~~text
dev2: /dev/nvidia0
dev3: /dev/nvidiactl
dev4: /dev/nvidia-uvm
dev5: /dev/nvidia-uvm-tools
unprivileged: 1
~~~

The original dev0 and dev1 mapped /dev/dri/renderD128 and /dev/dri/card0. With DRM/modeset unloaded those host nodes disappeared and Proxmox could not apply changes. Because this CT only needed CUDA, the operator removed those two entries while the CT was stopped:

~~~bash
pct set 100 -delete dev0,dev1
pct start 100
pct exec 100 -- ls -l /dev/nvidia-uvm /dev/nvidia-uvm-tools
pct exec 100 -- nvidia-smi
~~~

Do not remove DRI entries if the container needs hardware video or graphics access. Recreate them or restore DRM configuration when needed. The container restart applies new device-node bindings; host and guest nvidia-smi alone do not prove that CUDA works. Run a small inference.

## D. GPU reset diagnostic (optional, workload must be stopped)

With the CT stopped and all other GPU clients and pollers exited:

~~~bash
nvidia-smi --gpu-reset -i 0
~~~

On the test system this restored low idle. Use the correct GPU ID or UUID on multi-GPU systems. It destroys live GPU state, is not guaranteed to work and may require a reboot/power cycle on failure. NVIDIA describes restrictions in its [nvidia-smi manual](https://docs.nvidia.com/deploy/nvidia-smi/index.html). Validate health afterward. This is not the live-model technique.

## E. Live-model experiment

This uses a system suspend preparation interface while the host stays awake. Treat it as exploratory; it could suspend multiple NVIDIA devices, block requests, fail or crash applications. Do not run with an active inference, display session or shared GPU workload.

Before trying it:

~~~bash
grep -E 'PreserveVideo|TemporaryFile|RegistryDwords|SuspendNotifiers' /proc/driver/nvidia/params
df -h /tmp /var/tmp
findmnt -T /tmp
findmnt -T /var/tmp
free -h
~~~

NVIDIA's [older driver power management documentation](https://download.nvidia.com/XFree86/Linux-x86_64/460.56/README/powermanagement.html) describes backing up VRAM in an unnamed temporary file, with space sized to total installed VRAM plus approximately 5%, on a compatible filesystem. Confirm behavior for your installed driver. On this single 12 GiB GPU allow at least ~13 GiB of usable space and adequate headroom. A tmpfs size limit is not actual available RAM. A disk-backed path may add I/O and wear. The tested host had 32 GiB tmpfs at /tmp, ~800 GiB free on /var/tmp's ZFS filesystem, and an empty TemporaryFilePath parameter. The actual backing location was not determined.

Restart Strata; wait until the startup request is complete and no other work is pending. Block incoming requests for the entire transaction. Check the idle measurement, then on the host:

~~~bash
time (
  echo suspend > /proc/driver/nvidia/suspend &&
  echo resume > /proc/driver/nvidia/suspend
)
~~~

The above is the exact experimental command, not a robust error-handling implementation. If either write errors, inspect kernel logs and driver state, attempt the appropriate recovery under a maintenance window, and reboot if required. Do not repeatedly issue suspend blindly. Do not kill an in-progress operation merely because it takes tens of seconds.

After resume:

~~~bash
nvidia-smi
free -h
dmesg -T | tail -60
~~~

Confirm VRAM allocations remain, no new serious driver errors occurred, and actual CUDA inference succeeds. Check output, rate and return to idle. The original observation retained ~11.3 GiB-class VRAM allocations (11,330 MiB) and took 40.432 s to suspend/resume, with approximately 73 W observed over 45 s. Low idle of ~19–20 W returned after subsequent inference.

## F. Automation guidance

Prefer no periodic operation until reproducibility is established. Ideally invoke once after engine readiness, before opening admission of normal requests, provided testing confirms this is necessary and sufficient. The host should own the privileged action. If an API proxy or scheduler is used, it must prevent new requests and wait for every GPU operation to finish before entering suspend. Utilization=0 in nvidia-smi is not sufficient synchronization.

A Home Assistant button via a constrained host-side service is a possible future manual control, not yet implemented. Use explicit authorization, request interlocking, clear operation status, failure handling and no unrestricted root command channel. A timed polling controller is intentionally not included.

## G. Rollback

Stop clients; restore the original modprobe settings, unload/reload through the normal driver procedure or reboot, and recreate any stale device nodes. Restore previous suspend services/notifiers and DRI bindings if needed. Verify loaded values, GPU health, CUDA function and wall power. Avoid unattended module reloads on shared servers.
