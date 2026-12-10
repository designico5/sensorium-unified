# Initial implementation matrix

| Area | Executable evidence | Demonstration/simulation evidence | Current classification |
|---|---|---|---|
| Root React UI | TypeScript components, Web MIDI scan hooks, Web Audio and Express server | Random meter data, demo devices, firmware sequences, generated recovery actions | `PARTIAL` + `DEMO` + `SIM` |
| V2 React frontend | Component entry points and Zustand/Yjs stores | Some display values and data feeds still need readback verification | `PARTIAL` |
| V2 Rust workspace | Workspace manifests, contracts and several crate implementations | Stub crates, WIP sync and missing WebTransport runtime | `PARTIAL` |
| V2 Tauri | IPC source and Tauri configuration | Packaging and hardware end-to-end acceptance pending | `PARTIAL` |
| Observer app | Static app, local analyzer and boundary tests | Snapshot is static and must not be interpreted as live | `IMPLEMENTED` for offline inventory boundary |
| Harness | Markdown, ADRs, eval definitions, hooks and workflows | Agents and self-healing execution are not proven in repository runtime | `PARTIAL` |
| MIDI 2.0 | UMP parser and route code may exist | QUIC/WebTransport transport and hardware MPE acceptance require validation | `PARTIAL` |
| WebGPU visual | Config/shader references may exist | No real GPU throughput or target-device measurement shown | `PLANNED` / `NOT_EVALUATED` |
| Local AI | Template and config code may exist | Real model, hot reload and inference measurements are incomplete | `PARTIAL` / `NOT_EVALUATED` |
| CRDT sync | Automerge code and tests exist | Version/API drift and network sync require re-verification | `PARTIAL` |
| Firmware/failsafe | UI workflows and download scripts exist | Firmware state and hardware commands are not a live implementation guarantee | `DEMO` / `SIM` |
| Apple native plugin | Swift and architecture examples exist | No native build, signing or Apple test evidence | `PLANNED` |
