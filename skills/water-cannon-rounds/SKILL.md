---
name: water-cannon-rounds
description: Use when a Carnival ticket changes Water Cannon ammunition, hit values, replay, or when a final score is recorded.
---

# Water Cannon rounds

A new round starts at zero points with 15 shots. Each successful fire uses one shot, even on a miss. The upper, middle and lower rails currently award 30, 20 and 10 points per hit. The value follows the target's speed, so check the scoring formula when changing a rail.

An empty tank stops further firing. The round stays open until every shot in flight hits or leaves the play area. Include the last hit before recording the final score once. Starting a replay gives the player a fresh tank and score.

For example, a player has 30 points and no shots in flight. They fire the last shot at the middle rail. While it is airborne the round is still in progress. A hit ends that round at 50 points. A miss ends it at 30.

Check the [round implementation](../../src/games/water-cannon/game.ts) and [round tests](../../src/games/water-cannon/game.test.ts). If a ticket changes one of these outcomes, identify the old and new expected result in its acceptance case.
