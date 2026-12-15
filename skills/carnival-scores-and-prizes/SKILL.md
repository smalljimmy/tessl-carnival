---
name: carnival-scores-and-prizes
description: Use when changing Carnival leaderboard rankings, score storage, tie-breaking, or prize eligibility.
---

# Scores and prizes

Rank scores separately for each game. Higher scores rank first. For equal scores, the earlier recorded entry ranks first. An unplayed game has no best score. A completed round worth zero is a recorded score. Accept finite, nonnegative scores and round them to integers when recording.

Each game keeps at most 50 entries. If a browser refuses a storage write, the round still finishes and the scores remain available for the current page load.

Where a game supplies prize tiers, choose the highest minimum score the player reaches. A player exactly on the threshold qualifies. Below the lowest threshold, no tier qualifies. The tier list belongs to the game using the helper.

For a demo with Bronze at 100 and Silver at 250, scores of 99, 100, 249 and 250 should yield no prize, Bronze, Bronze and Silver. These are example thresholds from the prize tests.

Check the [scoreboard](../../src/carnival/scores.ts), [score tests](../../src/carnival/scores.test.ts), [prize helper](../../src/carnival/prizes.ts) and [prize tests](../../src/carnival/prizes.test.ts).
