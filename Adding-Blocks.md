# Adding Blocks

Stateworks uses block definitions to determine which Minecraft blocks a state set applies to.

A block definition identifies the blocks that should use a particular Stateworks state set.

## Block Definitions

A state set can be associated with one or more Minecraft blocks.

For example:

```json
{
  "blocks": [
    "minecraft:repeater"
  ]
}
```

This tells Stateworks that the `minecraft:repeater` block can use the associated state set.

## Multiple Blocks

A definition can apply to multiple blocks:

```json
{
  "blocks": [
    "minecraft:repeater",
    "minecraft:comparator"
  ]
}
```

This allows related blocks to share a state definition when appropriate.

## Block Tags

Block tags can also be used when a definition should apply to a group of blocks.

This is useful when a state system is intended to support many blocks without listing every block individually.

## Matching

When Stateworks evaluates a block, it checks the block against the available definitions to determine whether a state set applies.

The block's normal Minecraft `BlockState` remains unchanged.

Stateworks adds its own virtual state information on top of Minecraft's existing state system.

## Resource Packs

Block definitions determine **which blocks** a state system applies to.

The visual appearance of those states is handled separately by the resource-pack format.

See [[Animation Format]] for information about defining visual animation data.