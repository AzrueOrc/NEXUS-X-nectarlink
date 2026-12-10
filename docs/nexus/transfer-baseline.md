# NEXUS downstream integration: transfer baseline

NEXUS is an independent downstream fork of [NectarLink](https://github.com/thtbee/nectarlink). Keep the upstream desktop and Android UI, protocol, transport, permission defaults, integrity checks, and recovery behavior. Maintain upstream attribution and licensing. This branch is source-only; do not distribute modified binaries under the original name or logo.

## First increment

The existing desktop transfer card now displays the sampled application-level byte rate in decimal byte and bit units (MB/s and Mbps for high rates, smaller units for slow transfers). It is **not** USB bus speed, Wi-Fi PHY rate, a per-path measurement, or an internet speed test. Both wired and wireless sessions use the existing transfer model; no transfer scheduling, path selection, security, or wire format has changed. Android UI and rate reporting are unchanged.

## Baseline and acceptance

Compare the exact upstream baseline commit `83946de548ded28d951437004e12667a9f13095e` with the candidate on the same devices, OS, cable, storage, and network. Do not mix decimal MB/s with binary MiB/s. Use three repeats per direction and condition, record median and range, and keep source files identical. Generate non-sensitive fixtures (1 GiB, 4 GiB, and a 1,000-file folder); record file counts, SHA-256 verification before and after, elapsed time, bytes, observed rate, transport, app versions, device models, and any errors. Report an unavailable transport as not tested, not a pass.

| Scenario | Expected |
| --- | --- |
| USB only, PC to Android and reverse | Correct completion and verified contents; record application throughput |
| Wi-Fi only, PC to Android and reverse | Same |
| USB and Wi-Fi available | Identify actual active path from existing connection diagnostics; do not infer path from speed |
| Disconnect USB mid-transfer with Wi-Fi available | Recovery with no corrupted or duplicated output; document interruption and resumed offset |
| Interrupt Wi-Fi and reconnect | Recovery; verified final contents |
| Pause and resume on each transport | Progress and ETA stop while paused; completion verifies |
| Slow / fast / zero rate | Correct SI conversion, no stale rate during pause or waiting |
| Large text / narrow desktop card | Both rate units and ETA remain legible; existing actions remain usable |

Run the upstream core tests, existing QML suite (including transfer card tests), and the upstream ignored release-mode transfer benchmarks where the required toolchain is available. The latter are synthetic benchmarks, not proof of actual USB or Wi-Fi throughput.

Acceptance: no integrity failures, no regression in existing recovery semantics, no unexplained median throughput decrease greater than 10% in comparable repeated runs (investigate measurement noise before drawing conclusions). No release until branding, application identity, updater/telemetry destinations and signing are reviewed and separated from upstream as appropriate. Do not publish upstream-branded modified builds.

Status: tests prepared; physical-device verification pending.
