---
name: midway-booth-access
description: Use when opening a new Carnival booth, changing the midway guide or deciding what players see for an unavailable game.
---

# Midway booth access

The registry determines which games players can enter. A registered game appears in the midway guide and its booth offers a Play link. An empty booth shows “Coming soon” and hides the Play link. An unknown game URL shows the midway.

For an availability change, check both ways a player discovers the game: its booth on the map and its entry in the guide. For the fallback, open `#/play/unknown-game` with that ID absent from the registry. The player should see the midway and be able to pick an available game.

Check the [game registry](../../src/carnival/registry.ts), [game discovery](../../src/games/index.ts), [midway layout](../../src/midway/world.ts) and [booth UI and router](../../src/main.ts).
