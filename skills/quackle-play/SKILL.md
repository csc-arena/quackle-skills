---
name: quackle-play
description: "Play a full Scrabble game in Quackle against an AI opponent by coming up with every move yourself (without using Generate choices), applying a structured strategy checklist and post-game postmortem, and export the completed .gcg game record."
---

# Quackle Manual Game Playing & Export

Use this skill whenever asked to play a Scrabble game in Quackle against an AI opponent (e.g., Speedy Player, Championship Player) and export the game record.

## Hard Rules

1. **Come up with your own moves — never use `Generate choices`.** Do not click `Generate choices`, `Ask ... Player`, or `Simulate` to find or pick plays during a game. The two non-scoring CSW24 word helpers may find or validate words only. You decide placement and strategy; `check_move.py` may verify the legality, score, and rack leave of a single move you have already chosen. It does not generate or rank moves.
2. **Play valid words in the active lexicon (e.g., CSW24).** Verify both the main word and every perpendicular cross-word before committing.

## 1. Preconditions

- Confirm Quackle is running on display `:0` with the requested lexicon (e.g., `csw24` with an up-to-date GADDAG database) and board (e.g., `Standard Scrabble`). If not, invoke the `quackle-setup` skill first.
- Maximize the Quackle window so the 15×15 board, rack, unseen tiles, `Move:` input box, and `History` tab are fully visible.
- If recording, call `recording_start` before starting the game and add `setup`, `test_start`, and milestone `assertion` annotations via `annotate_recording`.

## 2. Start a New Game

1. Click `New game` on the toolbar (or `Game -> New game...`, `Ctrl+N`).
2. Confirm the player list:
   - Human player (e.g., `New Player 1`, controller `Human`)
   - AI opponent (`Quackle`, set controller to `Speedy Player`, `Championship Player`, or the requested engine).
3. Click `OK` to deal the opening racks and render the board.

## 3. Pre-Move Checklist (Every Turn)

Play **1 turn at a time** and run through this 4-step checklist before typing a move:

1. **Threat & defense scan (first):**
   - Check if any Triple Word (`row 1/15`, `col A/O`) or Triple-Triple lane is open, or if an adjacent Triple Letter / Double Word hotspot (`B10`, `N10`, etc.) can be hit with a high-value tile (`J/Q/X/Z`).
   - **TW-distance check:** avoid landing hookable tiles (`A, E, S, Y`) 1–4 squares from an open TW (`A1/H1/O1/A8/O8/A15/H15/O15`) unless scoring 35+ or bingoing.
   - Block dangerous lanes before taking a slightly higher-scoring play elsewhere, and avoid opening parallel-play rows/columns for the opponent.
2. **Bingo, parallel-play & double-multiplier scan:**
   - In CSW24, run `wordfind.py` on the full rack plus each open single-letter anchor before settling for any non-bingo.
   - **Systematic 7- & 8-letter bingo scan:** whenever your rack is balanced or holds `S`/blank/`AEINRST`, strip common affixes (`-ER`, `-ED`, `-ES`, `-ING`, `-ATE`, `RE-`, `UN-`, `OVER-`) and test `rack + each open single-letter anchor` (`A, E, I, N, R, S, T`) for 8-letter bingos before settling for a non-bingo.
   - **Scan parallel plays beside existing words first:** check adjacent rows/columns along long words to stack 2–4 cross-words and hit TL/DW/TW squares (often worth 30–55 pts).
   - **Extend *through* anchors onto nearby premium squares:** don't stop a word at an anchor tile when extending 1–2 squares past it lands a high-value tile on a TL/DW/TW (e.g., hitting both `B14` DW and `F14` TL through `E14`).
   - Look for double-play overlaps (scoring a power tile `J/Q/X/Z` both across and down, or on DL/TL/DW squares).
3. **Score + rack-leave evaluation (not raw score alone):**
   - **Protect prime 4–5 tile bingo leaves** (e.g., `ACERT`, `AEIRS`, `EINRT`) when ≥20 tiles remain — a 17-pt play keeping `ACERT` beats a 27-pt dump leaving `OT`.
   - Actively shed duplicate vowels (`II`, `EE`, `OO`) and aim for a balanced 3–4 vowel/consonant leave.
   - Hold `S` and blanks unless scoring ~30+ or bingoing; don't burn an `S` for a <20 pt play.
   - If stuck with 5+ vowels, 6+ consonants, or an awkward `Q`/`V`/`W` clump with ≥7 tiles in the bag, exchange early rather than playing a weak 10-pt dump that keeps bad duplicates.
4. **Word-certainty & full-line cross-word gate:**
   - Never play an uncertain derived or inflected word (e.g., guessing `-ED`/`-ER`/`-S` on an uncommon stem) when a 100%-certain play exists — losing a turn to a phony challenge is a massive swing.
   - **Trace the entire contiguous row and column** for every tile you place, not just the immediately adjacent square (e.g., placing `O` under `H8=T` when `H1..H8` is `FAWNIEST` forms `FAWNIESTO`, not `TO`).

## Word lookup and board helpers

Use the word lookup and move-checking helpers only with the active CSW24 lexicon. The board and move-checking helpers assume the Standard Scrabble board. Run this setup once after `quackle-setup` has provided the CSW24 DAWG. It installs the four Python 3 helpers and builds `~/.cache/quackle/csw24.txt`; no compilation or extra dependencies are needed.

```bash
mkdir -p "$HOME/.local/bin" &&
cat > "$HOME/.local/bin/wordfind.py" <<'WORDFIND_PY'
#!/usr/bin/env python3
"""Find CSW24 words using rack tiles and optional fixed board letters."""

import argparse
from collections import Counter
from pathlib import Path
import re
from tempfile import NamedTemporaryFile


CACHE = Path.home() / ".cache/quackle/csw24.txt"
DAWG = Path.home() / "repos/quackle/data/lexica/csw24.dawg"
ALPHABET = "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
WORD_COUNT = 280_887


def dawg_words(path):
    data = path.read_bytes()
    alphabet = (" ".join(ALPHABET) + " ").encode("ascii")
    if (len(data) < 80 or data[0] != 1 or data[20] != 26
            or data[21:73] != alphabet):
        raise ValueError("expected a Quackle v1 English DAWG")
    nodes = memoryview(data)[73:]
    if len(nodes) % 7 or int.from_bytes(data[17:20], "big") != WORD_COUNT:
        raise ValueError("unexpected CSW24 DAWG size or word count")

    def visit(index, prefix):
        while index:
            start = 7 * index
            node = nodes[start:start + 7]
            if len(node) != 7 or len(prefix) >= 15 or (node[3] & 63) >= 26:
                raise ValueError("invalid English DAWG node")
            flags = node[3]
            word = prefix + ALPHABET[flags & 63]
            if any(node[4:7]):
                yield word
            yield from visit(int.from_bytes(node[:3], "big"), word)
            if flags & 64:
                break
            index += 1

    yield from visit(int.from_bytes(nodes[:3], "big"), "")


def build_cache(path):
    words = set(dawg_words(path))
    if len(words) != WORD_COUNT:
        raise ValueError(f"expected {WORD_COUNT} distinct CSW24 words, got {len(words)}")
    CACHE.parent.mkdir(parents=True, exist_ok=True)
    temporary = None
    try:
        with NamedTemporaryFile(mode="w", encoding="ascii", dir=CACHE.parent,
                                delete=False) as output:
            temporary = Path(output.name)
            output.write("\n".join(sorted(words)) + "\n")
        temporary.replace(CACHE)
    finally:
        if temporary is not None:
            temporary.unlink(missing_ok=True)


def load_words():
    if not CACHE.is_file():
        raise ValueError(f"missing {CACHE}; run wordfind.py --build-cache")
    words = set(CACHE.read_text(encoding="ascii").splitlines())
    if len(words) != WORD_COUNT:
        raise ValueError(f"unexpected word count in {CACHE}; rebuild it with --build-cache")
    return words


def matching_words(words, rack, pattern, anchors):
    counts = Counter(rack)

    def fits(letters):
        needed = Counter(letters)
        return sum((needed - counts).values()) <= counts["?"]

    results = []
    for word in words:
        used = len(word)
        if pattern:
            if len(word) != len(pattern):
                continue
            if any(p != "." and p != w for p, w in zip(pattern, word)):
                continue
            letters = "".join(w for p, w in zip(pattern, word) if p == ".")
            used = len(letters)
            match = used > 0 and fits(letters)
        elif anchors:
            used -= 1
            match = (0 < used <= len(rack)
                     and any(a in word and fits(word.replace(a, "", 1)) for a in anchors))
        else:
            match = used <= len(rack) and fits(word)
        if match:
            results.append((word, used))
    return sorted(results, key=lambda item: (-len(item[0]), item[0]))


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("rack", nargs="?", type=str.upper)
    options = parser.add_mutually_exclusive_group()
    options.add_argument("--pattern", type=str.upper, help="fixed letters and dots for rack tiles")
    options.add_argument("--anchor", nargs="+", type=str.upper, help="alternative single board letters")
    options.add_argument("--build-cache", nargs="?", type=Path, const=DAWG, metavar="DAWG")
    args = parser.parse_args()

    try:
        if args.build_cache is not None:
            if args.rack is not None:
                parser.error("--build-cache does not take a rack")
            build_cache(args.build_cache)
            print(f"Cached {WORD_COUNT:,} CSW24 words in {CACHE}")
            return
        if not args.rack or not re.fullmatch(r"[A-Z?]+", args.rack, flags=re.ASCII):
            parser.error("rack must contain A–Z or ? for blanks")
        if args.pattern is not None and not re.fullmatch(r"[A-Z.]{1,15}", args.pattern):
            parser.error("pattern must contain 1–15 letters or dots")
        if args.anchor and any(not re.fullmatch(r"[A-Z]", a) for a in args.anchor):
            parser.error("each anchor must be one letter")
        for word, used in matching_words(load_words(), args.rack, args.pattern, args.anchor):
            print(f"{word} [BINGO]" if used >= 7 else word)
    except (OSError, ValueError) as error:
        parser.exit(1, f"{parser.prog}: {error}\n")


if __name__ == "__main__":
    main()
WORDFIND_PY
cat > "$HOME/.local/bin/hooks.py" <<'HOOKS_PY'
#!/usr/bin/env python3
"""List CSW24 hooks or check complete cross-words."""

import argparse
import re

from wordfind import ALPHABET, load_words


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    commands = parser.add_subparsers(dest="command", required=True)
    commands.add_parser("hooks", help="find letters that can extend a word").add_argument(
        "word", type=str.upper)
    commands.add_parser("check", help="check all listed cross-words").add_argument(
        "words", nargs="+", type=str.upper)
    args = parser.parse_args()
    try:
        lexicon = load_words()
    except (OSError, ValueError) as error:
        parser.exit(1, f"{parser.prog}: {error}\n")
    if args.command == "hooks":
        word = args.word
        if word not in lexicon:
            parser.exit(1, f"{word}: invalid\n")
        front = " ".join(f"{letter}-" for letter in ALPHABET if letter + word in lexicon)
        back = " ".join(f"-{letter}" for letter in ALPHABET if word + letter in lexicon)
        print(f"Front: {front or '(none)'}\nBack: {back or '(none)'}")
        return 0
    valid = True
    for word in args.words:
        accepted = word in lexicon and re.fullmatch(r"[A-Z]{2,15}", word) is not None
        print(f"{word}: {'valid' if accepted else 'invalid'}")
        valid &= accepted
    return 0 if valid else 1


if __name__ == "__main__":
    raise SystemExit(main())
HOOKS_PY
cat > "$HOME/.local/bin/board.py" <<'BOARD_PY'
#!/usr/bin/env python3
"""Print the Standard Scrabble board from a saved Quackle GCG."""

import argparse
from pathlib import Path
import re


COLUMNS = "ABCDEFGHIJKLMNO"
SIZE = len(COLUMNS)
PREMIUM_ROWS = (
    {"TW": "AHO", "DL": "DL"},
    {"DW": "BN", "TL": "FJ"},
    {"DW": "CM", "DL": "GI"},
    {"DW": "DL", "DL": "AHO"},
    {"DW": "EK"},
    {"TL": "BFJN"},
    {"DL": "CGIM"},
    {"TW": "AO", "DW": "H", "DL": "DL"},
)
ACROSS = re.compile(r"([1-9]|1[0-5])([A-O])")
DOWN = re.compile(r"([A-O])([1-9]|1[0-5])")


def parse_position(position):
    if match := ACROSS.fullmatch(position):
        return int(match[1]) - 1, COLUMNS.index(match[2]), True
    if match := DOWN.fullmatch(position):
        return int(match[2]) - 1, COLUMNS.index(match[1]), False
    raise ValueError(f"invalid play coordinate {position!r}")


def premium_at(row, col):
    column = COLUMNS[col]
    premiums = PREMIUM_ROWS[min(row, SIZE - 1 - row)]
    return next((label for label, columns in premiums.items() if column in columns), ".")


def replay(lines):
    tiles = {}
    last_placement = []
    for number, line in enumerate(lines, 1):
        line = line.strip()
        if not line.startswith(">"):
            continue
        fields = line.partition(":")[2].split()
        if len(fields) < 2:
            raise ValueError(f"line {number}: incomplete GCG event")
        rack, event = fields[:2]
        if rack.startswith("(") or event.startswith("(") or event in {"timepenalty", "nonmove"}:
            continue
        if event == "--":
            if not last_placement:
                raise ValueError(f"line {number}: no placement to withdraw")
            for square in last_placement:
                del tiles[square]
            last_placement = []
            continue
        if event.startswith("-"):
            last_placement = []
            continue

        try:
            row, col, across = parse_position(event)
        except ValueError as error:
            raise ValueError(f"line {number}: {error}") from error
        if len(fields) < 3 or not re.fullmatch(r"[A-Za-z.]+", fields[2]):
            raise ValueError(f"line {number}: invalid play tiles")
        last_placement = []
        for offset, tile in enumerate(fields[2]):
            square = (row, col + offset) if across else (row + offset, col)
            if max(square) >= SIZE:
                raise ValueError(f"line {number}: play extends beyond the 15x15 board")
            existing = tiles.get(square)
            if tile == "." or existing is not None:
                if existing is None or (tile != "." and tile.upper() != existing.upper()):
                    raise ValueError(f"line {number}: play disagrees with the board")
                continue
            tiles[square] = tile
            last_placement.append(square)
    return tiles


def render(tiles):
    yield "   " + " ".join(f"{column:>2}" for column in COLUMNS)
    for row in range(SIZE):
        squares = (tiles.get((row, col)) or premium_at(row, col) for col in range(SIZE))
        yield f"{row + 1:>2} " + " ".join(f"{square:>2}" for square in squares)


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("gcg", type=Path, help="path to the saved .gcg file")
    args = parser.parse_args()
    try:
        with args.gcg.open(encoding="utf-8-sig") as saved:
            tiles = replay(saved)
    except (OSError, ValueError) as error:
        parser.exit(1, f"{parser.prog}: {error}\n")
    print("\n".join(render(tiles)))


if __name__ == "__main__":
    main()
BOARD_PY
cat > "$HOME/.local/bin/check_move.py" <<'CHECK_MOVE_PY'
#!/usr/bin/env python3
"""Check one proposed tile placement on a saved Standard Scrabble board."""

import argparse
from pathlib import Path
import re

from board import SIZE, parse_position, premium_at, replay
from wordfind import ALPHABET, load_words


TILE_POINTS = dict(zip(ALPHABET,
                       (1, 3, 3, 2, 1, 4, 2, 4, 1, 8, 5, 1, 3, 1, 1,
                        3, 10, 1, 1, 1, 1, 4, 4, 8, 4, 10)))
WORD_FACTORS = {"DW": 2, "TW": 3}
LETTER_FACTORS = {"DL": 2, "TL": 3}


def word_squares(tiles, square, across):
    row, col = square
    dr, dc = (0, 1) if across else (1, 0)
    while (row - dr, col - dc) in tiles:
        row, col = row - dr, col - dc
    squares = []
    while (row, col) in tiles:
        squares.append((row, col))
        row, col = row + dr, col + dc
    return squares


def word_score(tiles, placed, squares):
    points = 0
    multiplier = 1
    for square in squares:
        tile = tiles[square]
        premium = premium_at(*square) if square in placed else "."
        points += TILE_POINTS.get(tile, 0) * LETTER_FACTORS.get(premium, 1)
        multiplier *= WORD_FACTORS.get(premium, 1)
    return points * multiplier


def inspect_move(board, move, rack):
    fields = move.split()
    if len(fields) != 2 or not re.fullmatch(r"[A-Za-z.]+", fields[1]):
        raise ValueError("expected a coordinate and tiles, e.g. 8D WORD or H3 .AT")
    row, col, across = parse_position(fields[0].upper())
    placed = {}
    for offset, tile in enumerate(fields[1]):
        square = (row, col + offset) if across else (row + offset, col)
        if max(square) >= SIZE:
            raise ValueError("play extends beyond the 15x15 board")
        if tile == ".":
            if square not in board:
                raise ValueError("a dot must match an occupied square")
        elif square in board:
            raise ValueError("use a dot for an occupied square")
        else:
            placed[square] = tile

    if not 1 <= len(placed) <= 7:
        raise ValueError("place between one and seven rack tiles")
    if not board and (SIZE // 2, SIZE // 2) not in placed:
        raise ValueError("the first move must cover H8")
    leave = None
    if rack is not None:
        if not re.fullmatch(r"[A-Z?]{1,7}", rack):
            raise ValueError("rack must contain one to seven letters or ? for blanks")
        leave = list(rack)
        for tile in placed.values():
            needed = "?" if tile.islower() else tile
            if needed not in leave:
                raise ValueError(f"rack is missing tile {needed}")
            leave.remove(needed)
        leave = "".join(leave)

    tiles = {**board, **placed}
    main = word_squares(tiles, next(iter(placed)), across)
    crosses = [word_squares(tiles, square, not across) for square in placed]
    crosses = [squares for squares in crosses if len(squares) > 1]
    if board and not crosses and all(square in placed for square in main):
        raise ValueError("the move must connect to the board")
    if len(main) == 1 and crosses:
        main = crosses.pop()
    words = [
        ("".join(tiles[square] for square in squares), word_score(tiles, placed, squares))
        for squares in [main, *crosses]
    ]
    return words, 50 if len(placed) == 7 else 0, leave


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("gcg", type=Path, help="path to the saved .gcg file")
    parser.add_argument("move", nargs="+", help="one Quackle placement, e.g. '8D WORD'")
    parser.add_argument("--rack", type=str.upper, help="rack letters, using ? for blanks")
    args = parser.parse_args()
    try:
        with args.gcg.open(encoding="utf-8-sig") as saved:
            board = replay(saved)
        words, bingo, leave = inspect_move(board, " ".join(args.move), args.rack)
        lexicon = load_words()
    except (OSError, ValueError) as error:
        parser.exit(1, f"Illegal: {error}\n")

    legal = True
    for index, (word, _) in enumerate(words):
        accepted = word.upper() in lexicon
        legal &= accepted
        kind = "Main" if index == 0 else "Cross"
        print(f"{kind}: {word} ({'valid' if accepted else 'invalid'})")
    print(f"Legal: {'yes' if legal else 'no'}")
    if legal:
        print(f"Score: {sum(points for _, points in words) + bingo}"
              + (f" (includes +{bingo} bingo)" if bingo else ""))
        print("Rack leave: " + ((leave or "(empty)") if leave is not None else "(rack not supplied)"))
    return 0 if legal else 1


if __name__ == "__main__":
    raise SystemExit(main())
CHECK_MOVE_PY
chmod +x "$HOME/.local/bin/wordfind.py" "$HOME/.local/bin/hooks.py" "$HOME/.local/bin/board.py" "$HOME/.local/bin/check_move.py" &&
"$HOME/.local/bin/wordfind.py" --build-cache
```

- Rack only: `~/.local/bin/wordfind.py 'AINST?E'`. Quote racks containing `?` so the shell doesn't expand blanks.
- Fixed pattern: `~/.local/bin/wordfind.py ARONAGE --pattern 'B.......'` (use the actual fixed tiles and their exact positions). Each dot uses a rack tile; fixed letters use none.
- Open single-letter anchors: `~/.local/bin/wordfind.py AEIINST --anchor D A`. Each result uses one board letter, not both. `[BINGO]` means at least seven rack tiles were used.
- Hooks: `~/.local/bin/hooks.py hooks AT`. Cross-words: `~/.local/bin/hooks.py check QI ZA XU`. Pass each entire contiguous cross-word; the command exits non-zero if any are invalid.
- Board: `~/.local/bin/board.py /path/to/game.gcg` prints the current Standard Scrabble board with lowercase blanks and labels for unoccupied premium squares. It does not score or suggest moves.
- Candidate check: `~/.local/bin/check_move.py /path/to/game.gcg 'H3 .AT' --rack 'AEIRST?'`. Use dots for occupied squares, lowercase for newly played blanks, and quote racks containing `?`. It checks the complete main and cross-words, returns a non-zero status for an illegal move, and reports the score and remaining rack on a legal move. Always pass the current rack to verify tile availability.


## 4. Enter and Commit Moves

- Before typing a chosen tile placement into Quackle, run `check_move.py` on that move with the current rack and the latest saved board. For the opening turn, save the new game first.

1. **Type the move in the `Move:` box** using Quackle notation:
   - **Across:** `<row><col> <word>` — e.g. `11E BREWED`, `14A .LOOP` (use `.` for tiles already on the board)
   - **Down:** `<col><row> <word>` — e.g. `F6 ZE.`, `B12 .I.`
   - **Blanks:** lowercase letter for the blank tile (e.g. `dOUANI.R`)
   - **Exchange:** `exchange <tiles>` — e.g. `exchange OOQVY`
   - **Pass:** `pass`
2. **Stage before committing:** press `Return` to stage the move and check for any `Verify Play` warning dialog before clicking `Commit` — do not blindly batch `Return` + `Commit` on complex overlaps where an accidental keypress/click could confirm an invalid word.
3. **If a word is challenged/rejected:** do not force an invalid word onto the board; click `No` on `Verify Play` to cancel and pick a legal play, or if challenged off, note it transparently in the post-game report.
4. Wait for the AI opponent to respond (~2 s for Speedy Player; ~5–15 s for Championship Player), take a screenshot, and repeat.
   - After each opponent turn, press `Ctrl+S` in Quackle, then run `~/.local/bin/board.py /path/to/game.gcg` on the saved game.
5. **Endgame (≤7 unseen tiles / empty bag):** inspect the exact unseen tiles (opponent's rack) on the right and plan a 1–2 turn out-play to capture the `2*(remaining)` bonus while blocking big replies. Prefer going out immediately over scoring ~5 extra points while leaving 1 tile, since going out denies the opponent another turn. **Plan the out before the bag empties (≤10 tiles in bag):** before each play, name the word(s) that will empty the remaining rack in one or two turns and where they fit; do not take a high-scoring one-tile play (e.g. `14N X(U)` +36 leaving `FGINO`) if the leftover tiles have no out-play, because the opponent then goes out and collects `2*(remaining)`.
6. Continue until the status bar reports `Game over.` and the final out-bonus is recorded in `History`.

## 5. Export and Post-Game Postmortem

1. Open `Game -> Save` / `Save as...` (`Ctrl+S`) and save the `.gcg` file in `/home/ubuntu/` with a descriptive name.
2. If recording, add a final `Game over` assertion and call `recording_stop`.
3. Read the exported `.gcg` file to verify all turns and the final score.
4. **Post-game review (strictly after Game Over):**
   - Optionally run Quackle's CLI reporter to quantify equity loss on every turn:
     ```bash
     cd /home/ubuntu/repos/quackle/build && ./test/libquackle_test \
       --mode=report --lexicon=csw24 --computer="Speedy Player" \
       --position=/home/ubuntu/<game>.gcg
     ```
   - **Run it from the `build` directory.** The lexicon is found relative to the working directory; from anywhere else the report still exits 0 but lists only exchanges (`xch ...`) and marks every play `your play: urp`. If the output looks like that, discard it and rerun from `build`.
   - Summarize score, bingos found/missed, top equity-loss turns, rack-leave discipline, and any defensive leaks or challenged plays.
5. Report the final score, highlights, and brief postmortem to the user, attaching the `.gcg` file, final board screenshot, and video recording (if created) via `message_user`.
