# Migration queue

## Phase A — documentation control

- [x] Documentation audit
- [x] Conflict register
- [x] Initial implementation matrix
- [ ] Complete file-by-file source matrix
- [ ] Full Markdown inventory for every source branch

## Phase B — isolated migration

- [ ] Copy `studio-observer-web` into `apps/observer`
- [ ] Verify Node and browser analyzers
- [ ] Verify boundary tests
- [ ] Do not expose observer data to live hardware paths

## Phase C — contract migration

- [ ] Inventory both proto/spec generations
- [ ] Select canonical contract authority
- [ ] Generate Rust/TypeScript bindings
- [ ] Add contract drift gate

## Phase D — runtime migration

- [ ] Audio/DSP
- [ ] MIDI/UMP
- [ ] Sync/CRDT
- [ ] Visual/WebGPU
- [ ] Local AI
- [ ] Chaos/Health
- [ ] Tauri shell

## Phase E — surface migration

- [ ] V2 desktop frontend
- [ ] MA-II-MI prototype
- [ ] Legacy bridge UI after feature review
- [ ] Marketing and press material under editorial archive

## Stop conditions

Stop migration when:

- source and destination commit are not recorded
- implementation status is unknown
- generated output is mistaken for hardware truth
- network/hardware paths are not safely bounded
- dependency or license conflict remains unresolved
