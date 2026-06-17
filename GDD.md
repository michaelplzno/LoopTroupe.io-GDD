# LoopTroupe.io Game Design Document

## Core Loop

1. Watch the current troupe replay on the metronome.
2. Drag a route to record a new ghost loop.
3. Release to commit that performer to the troupe.
4. Use the growing crowd to hold switches, shove blocks, screen rivals, or time movement through gates.
5. Clear the objective and move to a harder stage.

## Game Feel

The player is not directly commanding units moment to moment. They are conducting a little machine made of past performances. The best moments should feel like discovering that a messy crowd has become a precise dance.

## Mechanics Backlog

- Beat-quantized loop start and end.
- Loop erase, mute, solo, and color tagging.
- Switches requiring minimum ghost counts.
- Blocks with weight classes.
- Rival troupe paths that contest space.
- Level goals that open when multiple conditions are held.
- Room codes for collaborative sessions.
- Persistent public challenge boards.

## Technical Notes

- SWGEngine powers the HTML5 canvas applet.
- The current backend should start as a WebSocket loop relay.
- Early state can be in memory; persistence can wait until the core toy is fun.

