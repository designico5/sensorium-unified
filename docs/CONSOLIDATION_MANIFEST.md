# Consolidation manifest

| Unit | Source | Status | Destination |
|---|---|---|---|
| V2 frontend | `sensorium-v2/packages/frontend/` | baseline candidate | `apps/desktop/` |
| V2 Tauri shell | `sensorium-v2/src-tauri/` | integration candidate | `apps/desktop/src-tauri/` |
| Rust workspace | `sensorium-v2/crates/` | implementation candidate | `crates/` |
| MA-II-MI | `sensorium-v2/apps/ma-ii-mi-prototype/` | demo/prototype | `apps/ma-ii-mi/` |
| Legacy UI | `src/` | legacy review | `archive/legacy/src/` |
| Legacy Tauri | `src-tauri/` | legacy review | `archive/legacy/src-tauri/` |
| Harness | `sensorium-harness/` | governance tooling | `tools/harness/` |
| Observer | `studio-observer-web/` | verified isolated app | `apps/observer/` |
| Live remote | `live-remote/` | unknown experiment | `archive/legacy/live-remote/` |

Excluded: `target/`, `.turbo/`, `dist/`, caches, secrets, binaries and unapproved media.
