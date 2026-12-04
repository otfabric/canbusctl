# Testing

| Command | What |
|---------|------|
| `make test` | All tests with the race detector; Linux interface tests skip without vcan0 |
| `make test-vcan` | The same on Linux, one package at a time, failing (not skipping) when vcan0 or vcan1 is missing |
| `make coverage` | Whole-module coverage (`-coverpkg=./...`), gated at 90 % |
| `make coverage-pkg-check` | Every package at least `COVER_PKG_MIN` (90 %); lowest measured in CI: 93.7 % (cmd). The vcan job runs it |
| `make e2e` | End-to-end tests of the built binary (Linux parts need vcan0, vcan1) |
| `make interop` | The binary against the canbus-interop images (Docker, vcan0) |
| `make fuzz` | Fuzz targets of the structured inputs (frame notation, `signal=value`, filters, trace format, database kind, identifiers, hex bytes and data, CAN XL notation, fault probabilities, `--slcan-*`, send bounds, package names, signal values) and of the read-only commands (`trace info/convert`, `dbc inspect/validate/decode/encode/convert/generate`) on fuzzed files through `cmd.Run`. Failing inputs stay in `testdata/fuzz` |
| `make cross` | vet for every release platform, linux/arm (32-bit) included |
| `make check` | fmt, staticcheck, golangci-lint, vet, cross, govulncheck, test, coverage, coverage-pkg-check |

Per-package override: the root package main is not gated (`COVER_PKG_SKIP`). It only calls `cmd.Execute`; the e2e suite runs the built binary, which `go test` coverage does not instrument.

**In-process command tests** (`cmd/*_test.go`) run the real command tree
through `cmd.Run` with captured streams and check exit codes, text and JSON.
Commands that receive run on the in-process virtual bus while the test sends
frames on it; ISO-TP sender and receiver run as two concurrent invocations.
Tests synchronise with the commands without sleeping: a receiving command
calls the unexported `readyHook` (`cmd/root.go`) once it has opened its
interface and waits, and the tests send, start the peer or interrupt only
then (`onReady`, `readySignals` in `cmd/helpers_test.go`); a transmitting
command is interrupted once its first frame arrives on a port of the
virtual bus. Commands that need a transport the test controls replace
`openTransport` (a source that yields given frames, a sink that keeps what
is sent: `cmd/limits_test.go`).
Golden files (`cmd/testdata/golden`, regenerate with
`go test ./cmd -update`) pin `dbc inspect` and `dbc decode` output.

**vcan tests** (`cmd/*_linux_test.go`) exercise interfaces, info, stats,
monitor (with `-o`), record, send, send-fd, replay, simulate, inject and
bridge (vcan0 ↔ virtual, vcan0 ↔ vcan1 under faults) on real vcan
interfaces, and ISO-TP between the userspace stack and the kernel in both
directions (`--kernel`, `--fc-delay`). They need

```sh
sudo modprobe vcan; sudo modprobe can-isotp
for i in vcan0 vcan1; do sudo ip link add $i type vcan && sudo ip link set $i mtu 72 up; done
```

Packages share the interfaces: run them with `go test -p 1` (the make
targets do).

**End-to-end tests** (`e2e/`) build the binary and drive it as separate
processes: a simulated trace through every format (candump → JSON Lines →
pcap → ASC → BLF → candump …) decoding identically, KCD round trips; on
Linux, replay → record → convert → replay → monitor on vcan for every
format, ISO-TP between two canbusctl processes and against the kernel, a
bridge process between vcan0 and vcan1.

**Chaos tests** (`e2e`, `TestChaosISOTPThroughBridge`): ISO-TP through a
bridge process that drops, duplicates and delays frames, over several seeds,
never delivers wrong data (the receiver reports the exact message or an
error), some messages get through, and with every fault (reorder and corrupt
too) all processes return by their deadlines.

**Seeded fault sweeps** (`cmd/chaos_test.go`, `cmd/chaos_linux_test.go`):
`inject` and `bridge` (two in-process virtual buses; vcan0 → vcan1 on
Linux) over several seeds and fault sets check that the counters add up
(forwarded = received − dropped + duplicated, and as many frames arrive),
no frame is invented or delivered more than twice, payloads are intact
without `--corrupt`, the order is kept without `--reorder`, the same seed
gives the same frames, the bridge returns within its duration and no
goroutine is left. `CANBUS_CHAOS_ITERATIONS` sets the number of seeds.

**Hostile input** (`cmd/hostile_test.go`, `cmd/safety_test.go`,
`cmd/interrupt_test.go`, `e2e/hardening_test.go`, `e2e/signal_unix_test.go`):
huge, deep and out-of-range databases; traces with timestamps out of range
and frames a target format cannot hold (exit 10 and no output file);
garbage and over-long lines on stdin; the transmit bounds; `--yes` for every
transmitting command; SIGINT and SIGTERM of the long-running commands; the
bounds of SECURITY.md "Limits" (`cmd/limits_test.go`, a FIFO database in
`cmd/limits_unix_test.go`), trace outputs whose writes fail (a FIFO whose
reader closed, `cmd/output_unix_test.go`; `/dev/full`,
`cmd/output_linux_test.go`), terminal escapes from databases and traces
(`cmd/escape_test.go`), and the int flags at the 32-bit boundary
(`cmd/intflag_test.go`: on a 32-bit platform a value beyond 32 bits exits 2;
CI runs every test as linux/386, the job "Tests on linux/386").
Output paths: `..` is resolved as given, a symbolic link is followed (its
target written, keeping its mode; an existing file keeps its mode too),
converting a trace onto itself is refused.

**Interop tests** (`interop/`, build tag `interop`) run the binary against
the pinned canbus-interop images: `send`/`send-fd` → can-utils, python-can,
socketcan-rs and Scapy receivers; their senders → `monitor --format json`; `isotp send`/`receive`
↔ the kernel (can-utils) and python-can-isotp, and `--kernel` →
python-can-isotp; `dbc decode`/`encode` against cantools and canmatrix (DBC
and ARXML fixtures); `dbc convert --to kcd` read back by canmatrix; `record`
.asc/.blf/.trc/.log read by python-can (`log-convert`). A capability an image
lacks is a recorded skip, never a pass; deliberate differences are recorded
as known differences (`CANBUS_INTEROP_REPORT` writes the matrix).

**Kernels workflow**: the vcan, kernel ISO-TP, bridge, end-to-end and chaos
tests also run in virtme-ng microVMs booted with the Ubuntu generic kernel
and mainline 6.1, 6.6, 6.12 and 6.18 (`scripts/microvm-test.sh`).

`CANBUS_REQUIRE_VCAN=1` turns a missing interface into a failure;
`CANBUS_REQUIRE_ISOTP=1` does the same for the can-isotp module, which
GitHub's hosted runners lack (the kernel ISO-TP test skips there and runs in
local Linux VMs).

**Interop at the time of v0.11.2** (CI Interop workflow, amd64 and arm64,
2026-11-13, canbus-interop v0.7.0 images, contract 1.4): 88 pass, 0 fail,
6 skips (CAN XL capabilities the stacks lack), 76 known differences, the
same as with v0.6.0.

**At the time of v0.3.0** (same VM, canbus-interop v0.3.0 images): interop
84 pass, 27 known differences, no skips (`record` .trc read by python-can
added); the end-to-end test against the kernel's slcan driver
(`TestSlcanKernel`, root, socat) passes, as in the Kernels microVMs;
whole-module coverage 92.4 % (macOS).

**Interop at the time of v0.2.2** (same VM, canbus-interop v0.2.0 images,
socketcan-rs and Scapy added): 83 pass, 27 known differences, no skips.

**Results at the time of v0.2.0** (Linux arm64 VM, kernel 7.0, vcan0, vcan1
and can-isotp): all tests pass with `-race`; whole-module coverage 94.2 %.
Interop with the pinned canbus-interop v0.2.0 images (contract 1.1): 63 pass,
27 known differences, no skips (with the v0.1.0 images, which lack ARXML and
log-convert: 54 pass, 19 known differences, 9 skips).

At v0.1.0: whole-module coverage 94.5 % (macOS, without the vcan tests:
94.4 %).

**Not tested here:** real CAN controllers (bit timing changes, bus-off, error
counters) — `configure` with real hardware is covered by the request encoding
tests in go-canbus only.

## Callback isolation matrix

CONC-R01 and CONC-R02 as policy 1.8 strengthened them (otfabric/engineering
`standards/concurrency.md`, "Application code execution"). The rows C1 to C12
apply where a tool runs application code: a function, interface or sink that
someone else supplies. canbusctl runs none:

- The packages outside `internal/` are `main`, `cmd` and the test-only `e2e`
  and `interop`; `cmd` exports `Run`, `Execute` and `SetBuildMeta`, none of
  which takes a callback. canbusctl loads no plugin, hook or script and starts
  no process.
- Its function values are its own or test seams: `readyHook` and
  `openTransport` (`cmd/root.go:40-51`, `cmd/transport.go:94`), which only
  tests replace, and the replay `OnFrame` (`cmd/frames.go:698`).
- Its goroutines run its own code and go-canbus's API, each ended by its
  command's context and joined: the bridge directions (`cmd/bridge.go:143-170`),
  the inject bridge (`cmd/inject.go:181-190`), the ISO-TP monitor receivers
  (`cmd/isotp.go:340-355`). Its mutexes guard its own settings
  (`cmd/transport.go:36`, `:80`) and the bridge's first error (`cmd/bridge.go:144`).
- What it passes into go-canbus (the slcan connection over a TCP serial server,
  `cmd/transport.go:63`, and the replay `OnFrame`) runs under go-canbus's
  execution model, reviewed there (otfabric/engineering
  `audit/reviews/policy-1.8/go-canbus.md`).

| Row | Status |
|---|---|
| C1 A callback blocks indefinitely | n/a: no application code; canbusctl's own callbacks into go-canbus are covered by its review |
| C2 A callback re-enters its API | n/a: as C1 |
| C3 A callback calls another API | n/a: as C1 |
| C4 A callback calls `Close` | n/a: as C1 |
| C5 Every execution reservation is occupied | n/a: canbusctl keeps no execution budget for application code |
| C6 Timeouts repeat under load | n/a: no application code is run or abandoned on a timeout |
| C7 A late result | n/a: no callback result of application code is applied |
| C8 An observer blocks or fails during a state change | n/a: no application observer; output goes to canbusctl's own streams |
| C9 A store fails | n/a: no persistence callback |
| C10 Panic or `runtime.Goexit` during a mutation | n/a: as C1 |
| C11 Shutdown while a callback is abandoned | n/a: as C1 |
| C12 No callback configured | n/a: no optional application callback |

## When CI runs

| Event | Workflow | What runs |
|---|---|---|
| Pull request | `pr.yml` | `docs.yml` (docsync, otfabric-policy) always; `ci.yml`, `interop.yml`, `kernels.yml` unless every changed file is documentation; then `OT Fabric Required Checks` |
| Push to a branch | none | nothing; dispatch `ci.yml`, `interop.yml`, `kernels.yml` to test a branch without a pull request |
| Push to `main` | `docs.yml` | the light checks; the merged commit was tested as the pull request's merge commit |
| Release | `release.yml` | the release workflow tests the release commit again |

Documentation means an added or modified `*.md` file outside `.github/`, `testdata/` and `vendor/`, other than `AGENTS.md` and `CLAUDE.md`. A deleted or renamed document, or any other file, runs everything. `OT Fabric Required Checks` fails unless every job that applies succeeded; its summary lists them.
