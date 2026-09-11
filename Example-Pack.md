# Example Pack

This page demonstrates the basic structure of a resource pack that uses Stateworks.

> **Alpha Notice:** Stateworks is currently in Alpha. The resource-pack format may change during development.

## Basic Structure

A Stateworks resource pack contains the normal Minecraft resource-pack files along with Stateworks definitions.

A simplified example looks like this:

```text
example_pack/
├── pack.mcmeta
└── assets/
    ├── minecraft/
    │   └── ...
    └── stateworks/
        ├── states/
        │   └── ...
        └── models/
            └── ...
```

The exact file locations and JSON structure are subject to change while the format is being developed.

## Example State

A Stateworks state can select a visual model.

Conceptually:

```text
activating
    ↓
stateworks:block/repeater_activating
```

The resource pack provides the model used to display that state.

## Example Transition

A transition can contain four visual frames between two states:

```text
inactive
   ↓
frame 1
   ↓
frame 2
   ↓
frame 3
   ↓
frame 4
   ↓
active
```

Each frame represents part of the visual change.

## How It Works

The process is divided between Stateworks and the resource pack:

```text
Minecraft Block
      ↓
Stateworks
      ↓
Virtual State
      ↓
Transition
      ↓
Resource Pack
      ↓
Visual Model
```

Stateworks determines the current state and transition information.

The resource pack determines how those states look.

## Creating Your Own Pack

To create a Stateworks resource pack:

1. Create a normal Minecraft resource pack.
2. Add the Stateworks definitions required for the blocks you want to support.
3. Add the models and other visual assets used by those definitions.
4. Enable the resource pack in Minecraft.
5. Test the states and transitions in-game.

## Example

A future example pack might define a repeater with these visual states:

```text
inactive
activating
active
```

The resource pack could then provide different models for each state and four transition frames for the visual change between them.

## Development Status

The example shown here is intended to demonstrate the concepts behind the format.

The exact JSON schema, file paths, and available features may change during Alpha development.

For the currently supported definitions, see [[Built-in State Sets]].