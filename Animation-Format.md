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
```

For example:

```text
activating
→
stateworks:block/repeater_activating
```

The resource pack controls what the model looks like.

## Transition Animation

When a Stateworks machine changes from one state to another, Stateworks can represent the transition using **4 animation frames**.

```text
State A
   ↓
Frame 1
   ↓
Frame 2
   ↓
Frame 3
   ↓
Frame 4
   ↓
State B
```

The transition frames are visual representations of the change. They do not create additional Minecraft gameplay states.

## Resource-Pack Control

Stateworks provides the state and transition information.

The resource pack provides the visual assets.

This separation allows different resource packs to give the same Stateworks state completely different appearances.

```text
Stateworks
    │
    │ state information
    ▼
Resource Pack
    │
    │ visual model
    ▼
Minecraft Renderer
```

## Model Names

Visual models use resource locations so that resource packs can organize their assets using namespaces.

For example:

```text
stateworks:block/repeater_activating
```

A resource pack can provide the corresponding model using its normal Minecraft resource-pack structure.

## Current Format

The animation and visual formats are still under development.

The exact JSON structure and resource locations may change during the Alpha development period.

See [[State System]] for information about how Stateworks states are determined.