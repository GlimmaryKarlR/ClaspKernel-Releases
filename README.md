# Clasp Kernel

## What it is

Clasp Kernel is the native foundation for ClaspOS — a two-policy microkernel prototype written in Rust, where the quantum hash is the root of trust. It is an early research build: a hosted binary that runs on macOS today, with VM boot planned for later.

The project goal is a shareable kernel for data that is unregulated, including workflows and knowledge. And a protected kernel for regulated data that allows for agents to communicate with encrypted data, but only specific non-propreitary and programmed things. 


**Latest release: v0.1.7**

## Two policies, one kernel

The draft implements two policy layers in a single binary:

| Layer | Industries | Egress | Sharing |
|---|---|---|---|
| **Regulated** | HEALTHCARE, FINANCIAL SERVICES / LENDING, ACCOUNTING & FINANCE, AUTONOMOUS VEHICLES & ADAS, AVIATION & AEROSPACE MAINTENANCE, BANKING & CREDIT RISK, CYBERSECURITY & IT INFRASTRUCTURE, ENTERPRISE GOVERNANCE & DELIVERY, ENTERPRISE HUMAN CAPITAL MANAGEMENT, FEDERAL COMPLIANCE & ATTESTATION, FINANCIAL TRADING & WEALTH MANAGEMENT, GLOBAL FINANCIAL OPERATIONS, GOVERNMENT & PUBLIC SECTOR, HEALTHCARE AI & CLINICAL INNOVATION, HIGHER EDUCATION & ACADEMIC RESEARCH, HUMAN RESOURCES & TALENT ACQUISITION, INSPECTION, NDT & QUALITY ASSURANCE, INSURANCE, IP PROTECTION & ANTI-COUNTERFEITING, LAWYERS & LEGAL, LEGAL TECH & EDISCOVERY, LIVE SHOW & THEME PARK CONTROL, MARITIME & UNDERWATER SYSTEMS, MEDICAL & ASSISTIVE ROBOTICS, MILITARY & DEFENSE TECH / AUTONOMOUS SYSTEMS, MINING & RESOURCES ENGINEERING, NEGOTIATIONS, NON-PROFIT & FUNDRAISING MANAGEMENT, PAYER OPERATIONS & PHARMACY BENEFITS, PHARMACEUTICAL & BIOTECH R&D, PUBLIC SAFETY & FIRST RESPONSE, RAIL & MASS TRANSIT, REAL ESTATE & PROPERTY MANAGEMENT, RENEWABLE ENERGY & UTILITIES, SCAM DETECTION & FRAUD PREVENTION, SOFTWARE SECURITY / APPLICATIONSEC, SPACE & SATELLITE SYSTEMS, WATER & NUCLEAR PROCESS CONTROL, WEARABLES & CONTINUOUS SENSING | Blocked | No — private, audited, isolated |
| **Unregulated** | GRAPHIC DESIGN, EDUCATION, ADVERTISING & MEDIA BUYING, AGRICULTURE & AGTECH, ARCHITECTURE, AUTOMOTIVE & INDUSTRIAL DESIGN, CONSTRUCTION, CONSULTING & STRATEGY, CUSTOMER EXPERIENCE & CRM, DATA SCIENCE & MACHINE LEARNING, E-COMMERCE & RETAIL OPERATIONS, EMBODIED AI & TELEOPERATION, ENGINEERING (MECHANICAL / CIVIL / STRUCTURAL), FASHION & APPAREL DESIGN, GAME DEVELOPMENT & 3D ANIMATION, HOSPITALITY & EVENT MANAGEMENT, HUMANOID & GENERAL-PURPOSE ROBOTICS, INDUSTRIAL AUTOMATION & ROBOTICS, INTERIOR DESIGN, JOURNALISM & DIGITAL PUBLISHING, LOGISTICS & SUPPLY CHAIN MANAGEMENT, COST & OPERATING MODEL TRANSFORMATION, MARKETING, MUSIC PRODUCTION & SOUND ENGINEERING, PROCUREMENT & SOURCING, SEMICONDUCTORS & FAB / CHIP DESIGN, SERVICE, AGRICULTURAL & CONSTRUCTION ROBOTICS, SMART BUILDINGS & HOMES, SOFTWARE ENGINEERING & DEVOPS, SOUND & VOICE-OVER POST-PRODUCTION, SPORTS TECHNOLOGY, URBAN PLANNING & GEOSPATIAL ANALYSIS, VENDING, CASH HANDLING & KIOSKS, VENDOR AI ASSISTANTS & COPILOTS, VERTICAL FARMING & CONTROLLED ENVIRONMENT AG, VIDEO PRODUCTION & FILM EDITING, WAREHOUSE & LOGISTICS ROBOTICS, WASTE & RECYCLING SYSTEMS, XR / SPATIAL COMPUTING | Allowed | Yes — encrypted agent mesh |

They are isolated at the process level: each layer only sees its own processes and capabilities, and an industry cannot cross layers. Switch layers at runtime with `MODE R` or `MODE U`, then choose an industry with `INDUSTRY <id>` (`INDUSTRY` alone lists this layer's choices).


## Running it

```bash
make build                        # cargo build --release
./target/release/clasp_kernel     # start the shell
```

You get an MS-DOS-style text prompt:

```
CLASP NATIVE  [Version 0.1.7]
Boot hash: 9d616e4284e8cfab

UNREGULATED:graphic_design> INDUSTRY education
UNREGULATED:education> MODE R
REGULATED:healthcare> INDUSTRY lending
REGULATED:lending> CLASP patient
REGULATED:lending> PS
```

Commands: `HELP`, `MODE R|U`, `INDUSTRY [id]`, `CLASP [name]`, `RUN <pid>`, `PS`, `CAPS`, `AIRLOCK <from> <to> <kind:value> [approved]`, `AUDIT`, `VERIFY`, `LLM <prompt>`, `DONE <pid>`, `EXIT`.

## Download

Grab the binary for your platform from the [latest release](https://github.com/GlimmaryKarlR/ClaspKernel-Releases/releases/latest):

| Platform | Artifact | Status |
|---|---|---|
| macOS (Intel x64) | `ClaspKernel-0.1.7-mac-x64` | Available |
| macOS (Apple Silicon arm64) | `ClaspKernel-0.1.7-mac-arm64` | Available |
| Windows (x64) | `ClaspKernel-0.1.7-windows-x64.exe` | Available (CI MSVC build) |
| Linux (x64) | `ClaspKernel-0.1.7-linux-x64` | Available (CI build) |
| Android (arm64, termux) | `ClaspKernel-0.1.7-android-arm64` | Available (CI + NDK) |
| WASM (wasip1 edge) | `ClaspKernel-0.1.7-wasm-wasip1.wasm` | Available — `no_std` core |

The same kernel and ClaspLLM are in every binary — the only difference is the target platform. The WASM module runs in WASI-capable edge runtimes; the core is `no_std` + `alloc`, with I/O confined to the hosted shell.

Verify it with the checksums in `CHECKSUMS.md`:

```bash
shasum -a 256 ClaspKernel-0.1.7-mac-x64
# or
sha256sum -c SHA256SUMS.txt
```

## Root of trust

`quantum_hash()` produces a 256-bit digest used for:

- **Boot hash** — identity of the running kernel image
- **Capability seals** — each permission token is bound to its policy, industry, action, and nonce
- **Workload identity** — each spawned process is identified by the hash of its spec

> The digest is a real **pure-Rust SHA-256**, dependency-free and deterministic on every target. REGULATED processes carry HMAC-SHA256 attestations in a hash-chained audit log (`AUDIT` / `VERIFY`), keyed from the local secret store. The scheme is symmetric: a verifier holds the same key. A future Phase 0 port of `quantumhasher2.py` can use the same `Digest` API.

## Airlock (research, off by default)

A one-way REGULATED → UNREGULATED diode for derived summaries. No raw record,
free text, file handle, or capability crosses the layers. Only allowlisted
typed aggregates are accepted: `count:0-10|10-100|100+`,
`risk:low|medium|high`, `trend:up|down|flat`. Sensitive industries require an
explicit `approved` flag, transfers are capped at three per source process,
and each transfer is audited on both sides. Enable with `CLASP_AIRLOCK=1`.

Re-identification from "anonymized" summaries is still possible — this is a
research feature, not a compliance control.

## ClaspLLM

There is a tiny language model inside the kernel, written from scratch in pure Rust with no dependencies. It is a blank-slate transformer — all weights are deterministic seeded values, with no downloaded model and no third-party weights — so the same binary can run anywhere Rust builds: a desktop, a refrigerator, or a car.

It has a fixed 127-token vocabulary and a bounded output space: it can only emit control tokens from an allowlist. That is the deliberate limit on what it can do. Three roles are combined:

- **Generation** — `LLM <prompt>` produces a short, in-domain answer made of control tokens
- **Policy awareness** — it knows whether the active layer is Regulated or Unregulated. On Unregulated it refuses PHI/patient prompts; on Regulated it refuses share/upload/cloud prompts
- **CLASP intent routing** — keywords map to domain tokens: design/vector → `<GRAPHIC_DESIGN>`, patient/health → `<HEALTHCARE>`, lending/credit → `<LENDING>`, education/course → `<EDUCATION>`, mobile/phone → `<MOBILE>`, accounting → `<ACCOUNTING>`, agriculture → `<AGRICULTURE>`, and so on. Industry tokens are layer-scoped: the model cannot emit an industry token from the other policy layer.

```
UNREGULATED:graphic_design> LLM design a vector asset
ClaspLLM[UNREGULATED]: <GRAPHIC_DESIGN> <UNREG> <EXPLAIN> <CLASP>
UNREGULATED:graphic_design> LLM patient health record
ClaspLLM[UNREGULATED]: <REFUSE> <HEALTHCARE> <UNREG>
```

The architecture is real — token and positional embeddings, causal multi-head attention, layer norm, feed-forward blocks, and an output head (25,664 parameters, two layers). Today a small hand-written prior biases the logits so the blank model still produces useful output; training replaces that prior later.

## What works today

- Hosted binary runs on macOS
- Two isolated policy layers with distinct industries and capabilities
- DOS-style interactive shell
- ClaspLLM: a from-scratch, blank-slate transformer with bounded, policy-aware output and CLASP intent routing
- Pure-Rust SHA-256 root-of-trust API with HMAC attestation and hash-chained audit for REGULATED workloads
- 37 unit tests covering hashing, HMAC attestation, airlock isolation, policy isolation, industry scoping, capability binding, process lifecycle, and the LLM
- One-command release pipeline (`make ship`)

## What doesn't exist yet

- Real quantum hash (Phase 0)
- Actual microkernel — no memory management, interrupts, or scheduling yet
- VM boot / UEFI (Phase 1)
- Measured boot or real capability enforcement (Phase 2)
- ClaspShell workspace, emitters, agent cluster in this environment (Phase 4)
- Hardware drivers (Phase 5)
