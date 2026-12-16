# quackle-skills


Devin skills for playing against [Quackle](https://github.com/quackle/quackle), the crossword game AI and analysis tool.

<div align="center">

[![Devin teaches itself Scrabble.](https://img.youtube.com/vi/FaMmUAmK6iM/maxresdefault.jpg)](https://www.youtube.com/watch?v=FaMmUAmK6iM)
</div>

Click to see a video of Devin playing Scrabble against Quackle. This is not about devin writing an engine to come up with the moves but using it's own harness and LLM calls to decide on the best move.

| Skill | Purpose |
| --- | --- |
| `quackle-setup` | Build Quackle on Linux and configure the CSW24 lexicon, its GADDAG, and the Standard Scrabble 15x15 board. |
| `quackle-play` | Play a full game against a Quackle AI player with every move chosen by Devin, never by `Generate choices`, then export the `.gcg` and review the game. |
| `quackle-ai-assisted-play` | Play a full game using Quackle's `Generate choices` move generator, then export the `.gcg`. |

## Use

This repository is a Devin plugin: `.devin-plugin/plugin.json` plus `skills/<name>/SKILL.md`. Install it in Devin from the repository URL.

Run `quackle-setup` first. The play skills assume its layout: the Quackle checkout at `/home/ubuntu/repos/quackle` and the build in `/home/ubuntu/repos/quackle/build`.
