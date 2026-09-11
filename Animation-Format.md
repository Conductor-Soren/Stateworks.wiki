# Animation Format

Stateworks allows resource packs to provide visual models for Stateworks states and their transitions.

The animation system is designed around **state changes**, rather than changing Minecraft's normal `BlockState`.

## State Visuals

A Stateworks state can reference a resource-pack model.

Conceptually:

```text
State
  ↓
State Visual
  ↓
Resource-pack model