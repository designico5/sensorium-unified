# Documentation audit — three primary areas

**Source branch audited:** `master` and the observer feature branch at `codex/sensorium-studio-observer-web-20260909`.
**Audit scope:** root Markdown, `sensorium-v2/`, and `sensorium-harness/`.
**Purpose:** separate documented intent, implemented behavior, demonstrations, plans and evidence gaps.

## Status vocabulary

- `IMPLEMENTED`: executable code exists and is locally visible.
- `PARTIAL`: implementation exists but key boundaries remain incomplete.
- `DEMO`: visible behavior or illustrative data stands in for an operational feature.
- `SIM`: generated telemetry or simulated hardware/system behavior.
- `PLANNED`: requirement or architecture described but not evidenced in executable code.
- `UNKNOWN`: no sufficient evidence to classify the claim.
- `NOT_EVALUATED`: no measured acceptance or production evidence exists.

## Root-document matrix

| Document | Documented purpose | Finding | Status | Migration decision |
|---|---|---|---|---|
| `README.md` | Product, V2, MA-II-MI, Rust core, run instructions | Broadly distinguishable from demo mode, but some product claims exceed visible hardware validation | `PARTIAL` | Retain as product vision; rewrite live claims around evidence levels |
| `Status.md` | Claims production completion and lists 138 tests | Executive summary is more confident than its V1/V2 and external measurement evidence | `PARTIAL` | Historical status snapshot, not production certificate |
| `REQUIREMENTS.md` | Runtime requirements and Windows setup | Includes OS firewall, Defender, Node and Ableton setup assumptions | `PARTIAL` | Replace with isolated, signed setup guidance |
| `TACHELES_ANALYSIS.md` | Hardware and low-latency architecture thesis | Contains strong technical claims; many values and zero-impact assertions are not measured evidence | `SIM` / `NOT_EVALUATED` | Concept analysis; preserve claims only as hypotheses |
| `SENSORIUM_PLANNING_AGENDA_v3_2026.md` | Twelve technology pillars and rollout plan | Explicitly records version drift, stubs and pending execution | `PLANNED` | Use as migration backlog, not completion report |
| `REPRODUCTION_GUIDE.md` | Reproduce the browser app and backend | Provides a detailed recipe, but generator assumptions include simulated/full-control behavior | `PARTIAL` | Convert into generated-from-verified-source documentation |
| `DESIGN_SYSTEM.md` | UI visual and interaction specification | Useful design tokens; calls links/telemetry “real” while code can be simulated | `DEMO` / `SIM` | Preserve UI system but bind data provenance |
| `HEX_BINARY_PINOUT_ENGINEERING_SPEC.md` | Hardware pinout and protocol detail | Detailed specification and example packets, no attached measurement evidence | `PLANNED` / `NOT_EVALUATED` | Archive as engineering research/spec until HIL validation |
| `MACOS_IOS_PLUGIN_SPEC.md` | Apple native plugin and Secure Enclave design | Conceptual Swift blueprint; no Apple build evidence | `PLANNED` | Separate native implementation from browser prototype |
| `MARKET_ANALYSIS_PATENT_STRATEGY.md` | Market, investor and patent analysis | Contains valuations and patent recommendations, not technical proof | `PLANNED` | Keep only if independently reviewed by counsel |
| `MICHAEL_JACKSON_RESONANCE_MANIFESTO.md` | Artistic resonance and 432 Hz concept | Creative concept, historical claims and frequency claims require review | `DEMO` / `NOT_EVALUATED` | Keep as artistic content, not product capability evidence |
| `PRESSKIT_PROMPTBOOK.md` | Marketing and campaign prompts | Explicitly promotional, with exaggerated failure and safety language | `DEMO` | Marketing archive only; never reuse as technical proof |
| `HANDOUT.md` | Trailer storyboard and core feature copy | Marketing scenario, includes 0% error, 15 ms shield and safe-lock language | `DEMO` / `SIM` | Rewrite before public use |
| `REASONIX_PROMPT_GUIDE.md` | Agent prompt for reproducing the app | Useful generation instructions, but says no mocks and complete output | `PLANNED` | Keep for historical AI-generation context |
| `plans/phase0-execution-plan.md` | Phase-zero execution work | Prescribes implementation and artifacts; not proof of execution | `PLANNED` | Execution queue |
| `plans/phase1-audio-engine-core.md` | Fundsp/rubato implementation | Plan-level design, partly superseded by later code | `PARTIAL` | Compare against current audio crate |
| `plans/phase2-midi-ump-parser.md` | UMP parser implementation | Scope and parser shape are clear, but text is plan-oriented | `PARTIAL` | Use for migration requirements |

## `sensorium-v2/` matrix

| Document | Finding | Status | Migration decision |
|---|---|---|---|
| `STATUS_ANALYSIS.md` | Records sync build failures and dependency drift | `PARTIAL` | Direct source for blocker history |
| `REDUNDANT_SELF_HEALING_PLAN.md` | Defines full sensing, diagnosis, remediation and learning phases | `PLANNED` | Keep under governance; do not present as runtime healing |
| `ultramize.md` | Converts implementation claims into industrial/readiness claims | `PARTIAL` | Use as feature inventory, audit each claim |
| `package.json` | Monorepo scripts exist | `IMPLEMENTED` | Migrate only if build is reverified |
| `Cargo.toml` | Workspace and dependencies exist | `PARTIAL` | Preserve dependency boundaries and dependency versions |
| `evals/M1...M7` | Evaluation definitions exist in varying depth | `PARTIAL` / `PLANNED` | Implement runners and measured evidence first |

## `sensorium-harness/` matrix

| Area | Finding | Status | Migration decision |
|---|---|---|---|
| `HARNESS_README.md` | Clearly states definition complete, execution not performed | `PARTIAL` | Migrate as governance documentation |
| `TODO.md` | Distinguishes existing artifacts from missing execution | `PLANNED` | Reuse as backlog with evidence references |
| `memory/project-context.md` | Records focus and pending execution | `PARTIAL` | Keep as current-state memory, not authority |
| ADR-001 NIH-Plug | Defines accepted audio architecture | `PARTIAL` | Migrate only after compiler/build verification |
| ADR-002 Automerge | Defines 2.0/Yjs architecture | `PLANNED` | Current source tree may use older Automerge |
| ADR-003 WebTransport | Defines QUIC transport and 0-RTT target | `PLANNED` | No claim until browser/network integration is measured |
| `agents/` | Describes specialist roles and runner shells | `PARTIAL` | Keep as tooling concepts; verify runner outputs |
| `skills/` | Reusable operating instructions | `IMPLEMENTED` for text; `PLANNED` for runtime | Migrate documentation, not assumptions |
| `evals/` | M1-M3 have code; M4-M7 are mostly specifications | `PARTIAL` | Split executable evals from proposed eval docs |
| `ci/` | Workflow definitions exist | `PARTIAL` | Activate only after destination CI ownership is established |
| `hooks/` | Some scripts exist, runner/merge hooks are missing | `PARTIAL` | Implement and test before release gates |
| `memory/architecture-decisions/` | Useful design intent and version decisions | `IMPLEMENTED` for text | Keep as ADR history |

## Major contradictions

1. **Production-readiness claims conflict with pending tasks.**
   - `Status.md` reports Phase I complete and high production readiness.
   - Harness and V2 status documents list missing builds, stubs, version drift and unexecuted gates.

2. **Real implementations are mixed with demos.**
   - Web-MIDI and Web-Audio code exists in `src/`.
   - Multiple device, firmware and automatic-healing behaviors are simulated or synthetic.

3. **Low-latency claims are not measured end-to-end.**
   - Some benchmark targets are documented.
   - Hardware callback, DAW roundtrip, Tauri desktop, network reconnect and HIL measurements are not evidence that all claims are met.

4. **Automerge and Yjs architecture differ by source state.**
   - ADRs and planning docs specify 2.0/Yjs/WebTransport.
   - Source manifests and status reports identify older or incomplete implementations.

5. **Harness claims runtime operation beyond available evidence.**
   - Harness README says definition complete and execution-ready.
   - Context/TODO files explicitly say runners, execution, benchmarks and agent runtime work remain pending.

6. **Marketing, patent and product documents overstate readiness.**
   - 0% error, zero-latency, industrial-standard and safe-lock claims are not sufficient evidence of certified behavior.

## Main migration implications

1. `README.md` should become the verified product overview, not a compilation of all desired claims.
2. Status reports should become dated, immutable snapshots linked to commit and measured evidence.
3. Harness ADRs and plans should remain separate governance artifacts.
4. Legacy UI code should not overwrite V2 frontend code without a feature-by-feature comparison.
5. Any migrated telemetry must identify source: real hardware, real network, model, simulation or demo.
6. Hardware and firmware claims require a separate HIL acceptance gate.
7. License/proprietary and nested MIT/Apache claims require legal clarification before redistribution.

## Immediate next artifact

Create a file-level implementation matrix for the following:

- root source UI and Web-MIDI entry point
- V2 frontend
- V2 Rust crates
- V2 Tauri shell
- Harness runtime and test files
- Observer app
