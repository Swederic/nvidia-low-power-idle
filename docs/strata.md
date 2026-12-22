# Strata benchmark and memory configuration

The primary result is a GPU idle-power observation, not a Strata tuning recommendation. This page records the workload to help reproduce it.

## Model and engine

Qwen4-35B-A3B Compact, 131,072 maximum tokens, one request at a time, NVIDIA CUDA. The launcher was installed under terminal/0.1.89 and the q4_lite CUDA 13 engine under 0.1.89-linux-x86_64-cuda-cuda13. The distribution release 0.2.37 was discussed; record the actual installed component versions when reproducing.

Working launcher invocation inside the CT:

~~~bash
~/.local/bin/strata launch \
  --preset "Compact 128K" \
  --set ple-io=ram \
  --set prefill=8192 \
  --restart
~~~

Confirm actual engine arguments using:

~~~bash
ps -eo pid,comm,rss,args --width 4096 | grep '[s]trata'
~~~

The observed motor args included:

~~~text
--expert-cache auto --kv-grow --kv int8 --max-context 131072
--ple-io ram --prefill 8192 --conversation-cache-mib 12032
--mtp [model-specific MTP path] --spec 3 --spec-long-ctx 3072 --lookup-max-t 12
~~~

DFlash2 did not pass a startup safety test; MTP was active. Attempts to change KV type with the top-level --kv command did not reliably propagate: the live engine still showed INT8 after requesting FP8. Thus the apparent results for other requested KV types are not a valid format comparison. Verify every argument at the engine rather than assuming the CLI applied it.

## Prefill tuning

The same long Wikipedia prompt contained 72,561 tokens. The exact article revision and prompt are not archived yet, so external readers cannot replicate the exact rates from this alone. A 32k context test refused the prompt rather than truncating it.

| PLE IO | Prefill block | Prefill tok/s | Decode tok/s | VRAM expert hit rate |
|---|---:|---:|---:|---:|
| direct | 4096 | 3559 | 117.5 | 94.9% |
| ram (unlocked) | 4096 | 4626 | 115.5 | 94.9% |
| ram (unlocked) | 8192 | 5593 | 120.3 | 95.4% |
| Same, after GPU suspend/resume | 8192 | 5435 | 120.5 | not recorded |

The direct IO run reached 3200 MB/s disk reads during prefill. No physical reads were observed during warm RAM-mode prefill. The block-size increase and PLE change together improved reported prefill by ~57% over the direct/4096 baseline. These are single-run observations.

## PLE and RAM

The PLE table is a large model-side lookup table in a separate Q8_0 GGUF file. Its mapped size was 21,250,416 KiB (~20.27 GiB). The live engine had:

~~~text
VmLck:         0 kB
VmPin:         0 kB
VmRSS:  36373576 kB
RssAnon:         4906320 kB
RssFile:        22524156 kB
RssShmem:        8943100 kB
~~~

The PLE mapping was fully resident, clean, file-backed, and unlocked. Strata explicitly logged that RLIMIT_MEMLOCK prevented locking but that pages were populated and reclaimable. The apparent ~13.6 GB system RAM reported in the UI therefore did not represent the process's total resident footprint. ~34.69 GiB RSS includes the file-backed pages. Anonymous plus shared was ~13.21 GiB. This does not establish a guaranteed 16 GB minimum; memory pressure may evict PLE data, reduce expert caches or cause allocation failure. CUDA-pinned memory accounting can differ from Linux VmLck/VmPin.

The engine's RAM expert tier changed from ~6.10 GiB / 5,766 experts with block 4096 to ~7.01 GiB / 6,564 experts with block 8192. The VRAM monitor showed ~11.5 GB and 6,123 cached experts. The conversation cache limit (~12 GiB) is a budget, not necessarily an allocation.

For comparison on other systems, report exact model pack/version, context length used and configured, prefill block, PLE mode, actual KV format, drafting mode, cache warmth, output length and quality settings. Use a fresh request and avoid accidental reuse of a cached prompt if benchmarking cold prefill.

Possible future tests: direct/8192 against ram/8192, mmap under various CT memory limits, repeated identical prompts without cached-prefix reuse, and independent CUDA workloads to separate Strata-specific behavior from driver behavior.
