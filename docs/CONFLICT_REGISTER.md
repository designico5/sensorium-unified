# Conflict register

| ID | Conflict | Evidence A | Evidence B | Required resolution |
|---|---|---|---|---|
| C1 | Industrial/production readiness | Root status claims near-98% completion and 138 passing tests | Later harness/V2 reports list unexecuted gates and stubs | Replace with dated commit/test evidence |
| C2 | Automerge state sync | ADR and plan specify Automerge 2.0 + Yjs | V2 source status identifies Automerge 0.7.0 | Resolve dependency and migration target |
| C3 | WebTransport MIDI | ADR defines real QUIC/MIDI transport | Execution plans and TODOs identify stubs | No live claim until integration test |
| C4 | Real versus demo telemetry | UI supports live-looking meters and diagnostics | Source code can use random simulations and preset data | Label every meter by provenance |
| C5 | Formal verification | Some status text declares proofs complete | Harness reports proof tools configured/not executed | List exact harness and pass result |
| C6 | Native Apple implementation | Spec describes Secure Enclave and native plugin | Source branch lacks implementation evidence | Move to specification/PLANNED status |
| C7 | 0 ms/low-latency claims | Marketing/specs claim sub-millisecond and zero impact | Benchmarks are planned or not hardware-measured | Remove absolute claims until measured |
| C8 | License | Root license says All Rights Reserved | Nested crate metadata declares MIT/Apache | Legal or owner clarification required |
| C9 | Harness autonomy | README and self-healing plans describe operational loops | TODO/report files say execution and runners are missing | Harness is tooling design, not runtime self-healing |
| C10 | Tauri generations | Multiple Tauri directories and versions exist | No direct migration decision between them | Compare one feature boundary at a time |
