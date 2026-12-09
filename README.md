# Sensorium Unified

A separate, controlled integration repository for bringing Sensorium variants into one coherent product without modifying the original [`designico5/sensorium`](https://github.com/designico5/sensorium).

## Boundaries

- The original repository remains unchanged.
- Source branches remain read-only provenance inputs.
- Generated build directories are excluded.
- `SIM`, `DEMO`, `PLANNED`, `UNKNOWN`, and `NOT_EVALUATED` remain explicit.
- No hardware, recording, release or recovery capability is accepted solely from UI text or generated status.

## Product layers

```text
apps/
  desktop/       Sensorium V2 desktop surface
  ma-ii-mi/      Mobile companion prototype
  observer/      Offline inventory and journal observer

crates/
  audio/
  midi/
  sync/
  visual/
  ai/
  contracts/
  chaos/

specs/
docs/
tools/
archive/
```

## Baseline

`sensorium-v2/` is the documented mainline candidate. Legacy `src/` code remains archived until function-by-function review.
