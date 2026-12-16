---
name: quackle-ai-assisted-play
description: "Play a full Scrabble game in Quackle against an AI opponent using Quackle's Generate choices move generator for lexicon-validated moves, and export the completed .gcg game record."
---

# Quackle AI-Assisted Game Playing & Export

Use this skill when explicitly asked to play a Quackle game using Quackle's built-in `Generate choices` move generator (essentially letting Quackle's GADDAG enumerate and rank legal plays) and export the `.gcg` record. For playing your own moves without `Generate choices`, use `quackle-play` instead.

## 1. Preconditions

- Confirm Quackle is running on display `:0` with the requested lexicon (e.g., `csw24` with an up-to-date GADDAG database) and board (e.g., `Standard Scrabble`). If not, invoke the `quackle-setup` skill first.
- Maximize the Quackle window (double-click the title bar) so the 15×15 board, rack, unseen tiles, and `Choices` / `History` tabs are fully visible at predictable coordinates.

## 2. Start a New Game

1. Click `New game` on the toolbar (or `Game -> New game...`, `Ctrl+N`).
2. Confirm the player list:
   - Human player (e.g., `New Player 1`, controller `Human`)
   - AI opponent (`Quackle`, default controller `Speedy Player`; switch to `Championship Player` or another engine if requested).
3. Click `OK` to deal the opening racks and render the board.

## 3. Play Lexicon-Validated Turns (via Generate choices)

**Hard rule:** Every word played must be valid in the active lexicon (e.g., CSW24).

1. Click `Generate choices` on the toolbar so Quackle's GADDAG enumerates only legal plays in the active lexicon along with score, leave, and valuation.
2. Select a legal move from the `Choices` list (normally the top-valued play, or a better tactical choice such as a high-scoring bingo or endgame out-play), click its row, and click `Commit` below the `Choices` list.
3. Wait for the AI opponent to respond (~2 s for Speedy Player; longer for Championship Player), then click `Generate choices` again for the next turn.
4. **Pacing:**
   - Early/midgame (>20 unseen tiles): you may batch 2–3 consecutive turns in one `computer` call when taking the top-ranked move.
   - Endgame (≤15 unseen tiles): play **1 turn at a time** so you can evaluate out-plays, bingos, and rack leaves and avoid clicking past Game Over.
5. Continue until the status bar reports `Game over.` and the final `2*(remaining)` out-bonus is recorded in `History`.

## 4. Export the Game (`.gcg`)

1. Open `Game -> Save as...` (or press `Ctrl+S`).
2. Save the game as a `.gcg` file in `/home/ubuntu/` with a descriptive name (e.g., `/home/ubuntu/quackle_csw24_vs_speedy.gcg`).
3. Read the exported `.gcg` file to verify all turns and the final score.
4. Report the final score and key highlights to the user, attaching both the `.gcg` file and a screenshot of the finished board via `message_user`.
