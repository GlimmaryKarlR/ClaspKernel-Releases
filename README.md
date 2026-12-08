# Clasp Kernel

## What it is

Clasp Kernel is the native foundation for ClaspOS — a two-policy microkernel prototype written in Rust, where the quantum hash is the root of trust. It is an early research build: a hosted binary that runs on macOS today, with VM boot planned for later.

This is the full "clasp" idea from Asimov's *Foundation*: two or more minds sharing one state, with the boundary between them enforced by a kernel rather than an app.

**Latest release: v0.0.3**

## Two policies, one kernel

The draft implements two policy layers in a single binary:

| Layer | Industry | Egress | Sharing |
|---|---|---|---|
| **Regulated** | Healthcare | Blocked | No — private, audited, isolated |
| **Unregulated** | Graphic Design | Allowed | Yes — encrypted agent mesh |

They are isolated at the process level: each layer only sees its own processes and capabilities. Switch between them at runtime with `MODE R` or `MODE U`.

The longer-term design (in `001.md`) separates these into two distinct kernels sharing a minimal microkernel base — the regulated one private, the unregulated one shareable.

## Running it

```bash
make build                        # cargo build --release
./target/release/clasp_kernel     # start the shell
```

You get an MS-DOS-style text prompt:

```
CLASP NATIVE  [Version 0.0.3]
Boot hash: 9d616e4284e8cfab

UNREGULATED:graphic_design> HELP
UNREGULATED:graphic_design> MODE R
REGULATED:healthcare> CLASP patient
REGULATED:healthcare> PS
```

Commands: `HELP`, `MODE R|U`, `INDUSTRY`, `CLASP [name]`, `RUN <pid>`, `PS`, `CAPS`, `DONE <pid>`, `EXIT`.

## Download

Grab the binary for your platform from the [latest release](https://github.com/GlimmaryKarlR/ClaspKernel-Releases/releases/latest):

- `ClaspKernel-0.0.3-mac-x64`

Verify it with the checksums in `CHECKSUMS.md`:

```bash
shasum -a 256 ClaspKernel-0.0.3-mac-x64
# or
sha256sum -c SHA256SUMS.txt
```

## Root of trust

`quantum_hash()` produces a 256-bit digest used for:

- **Boot hash** — identity of the running kernel image
- **Capability seals** — each permission token is bound to its policy, industry, action, and nonce
- **Workload identity** — each spawned process is identified by the hash of its spec

> The current hash is a **deterministic placeholder** (FNV-style), not the quantum hash. Phase 0 of the design ports `quantumhasher2.py` to a canonical Rust implementation with deterministic floating-point. The API is already the contract that implementation will fill.

## What works today

- Hosted binary runs on macOS
- Two isolated policy layers with distinct industries and capabilities
- DOS-style interactive shell
- Quantum-hash-shaped root-of-trust API (placeholder hash)
- 8 unit tests covering hashing, policy isolation, capability binding, and process lifecycle
- One-command release pipeline (`make ship`)

## What doesn't exist yet

- Real quantum hash (Phase 0)
- Actual microkernel — no memory management, interrupts, or scheduling yet
- VM boot / UEFI (Phase 1)
- Measured boot or real capability enforcement (Phase 2)
- ClaspShell workspace, emitters, agent cluster in this environment (Phase 4)
- Hardware drivers (Phase 5)

## Design

Full architecture and phased plan: [`001.md`](001.md).
