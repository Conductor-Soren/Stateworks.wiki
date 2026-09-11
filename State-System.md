# State System

Stateworks introduces **virtual states** that can represent information Minecraft's normal `BlockState` system does not expose.

A virtual state is derived by Stateworks from the current block, its surroundings, and its behavior. It can then be used by resource packs to select different visual models.

## Vanilla States vs. Virtual States

Minecraft already provides block states such as:

- `powered`
- `facing`
- `delay`
- `locked`

Stateworks does not replace these states.

Instead, it can expose additional information as virtual states.

For example:

```text
Minecraft BlockState
powered = true

Stateworks Virtual State
activating