---
name: quackle-setup
description: "Build and configure Quackle 1.1.0 on Linux with the CSW24 lexicon (plus GADDAG database) and the official Standard Scrabble 15x15 board, then launch the desktop app."
---

# Quackle Setup (CSW24 + Standard Scrabble Board)

Use this skill whenever asked to install, build, configure, or launch Quackle on a Linux VM with CSW24 (or another bundled lexicon) and the standard 15×15 Scrabble board.

## 1. Install Build Dependencies & Clone

1. Install Qt5 dev tools, CMake, and Ninja:
   ```bash
   sudo apt-get update && sudo apt-get install -y cmake ninja-build qtbase5-dev
   ```
2. Clone Quackle into `/home/ubuntu/repos/quackle` (skip if already present):
   ```bash
   git clone --depth 1 https://github.com/quackle/quackle.git /home/ubuntu/repos/quackle
   ```
   - Quackle 1.1.0+ already ships `data/lexica/csw24.dawg` (280,887 words) and `data/strategy/csw/`.

## 2. Build Quackle and `makegaddag`

Configure against `quacker/` (the top-level CMake project that pulls in `libquackle` and `libquackleio`) using Qt5:

```bash
mkdir -p /home/ubuntu/repos/quackle/build
cmake -S /home/ubuntu/repos/quackle/quacker -B /home/ubuntu/repos/quackle/build \
  -GNinja -DQT_VERSION=5 -DCMAKE_BUILD_TYPE=Release
cmake --build /home/ubuntu/repos/quackle/build --target Quackle makegaddag
```

## 3. Configure Standard Scrabble Board, CSW24 Settings, and GADDAG

**Important gotcha:** Quackle does not ship the standard Scrabble board layout (for trademark reasons). `BoardParameters()` is an empty 15×15 board with all multipliers set to 1, and `EnglishBoard` is a 13×17 dummy board.

Quackle stores settings via `QSettings` (org `Quackle.org`, app `Quackle`) in `~/.config/Quackle.org/Quackle.conf`, and user lexicon GADDAG files in `~/.local/share/Quackle.org/Quackle/lexica/`.

Compile and run a temporary C++ helper (`/tmp/setup_quackle.cpp`) linked against `libquackleio.a`, `libquackle.a`, and `Qt5Core` to:
1. Build the official 15×15 Standard Scrabble board (start square `(7,7)` = H8, 61 premium squares):
   - **Triple Word (8):** `(0,0),(0,7),(0,14),(7,0),(7,14),(14,0),(14,7),(14,14)`
   - **Double Word (17, incl. center star):** `(1,1),(2,2),(3,3),(4,4),(7,7),(10,10),(11,11),(12,12),(13,13),(1,13),(2,12),(3,11),(4,10),(10,4),(11,3),(12,2),(13,1)`
   - **Triple Letter (12):** `(1,5),(1,9),(5,1),(5,5),(5,9),(5,13),(9,1),(9,5),(9,9),(9,13),(13,5),(13,9)`
   - **Double Letter (24):** `(0,3),(0,11),(2,6),(2,8),(3,0),(3,7),(3,14),(6,2),(6,6),(6,8),(6,12),(7,3),(7,11),(8,2),(8,6),(8,8),(8,12),(11,0),(11,7),(11,14),(12,6),(12,8),(14,3),(14,11)`
2. Serialize and `qCompress` the board into `QSettings` under `quackle/boardparameters/Standard Scrabble`, and set:
   - `quackle/hasBeenRun` = `true`
   - `quackle/settings/lexicon-name` = `"csw24"`
   - `quackle/settings/alphabet-name` = `"english"`
   - `quackle/settings/theme-name` = `"traditional"`
   - `quackle/settings/board-name` = `"Standard Scrabble"`
3. Generate `~/.local/share/Quackle.org/Quackle/lexica/csw24.gaddag` from `/home/ubuntu/repos/quackle/data/lexica/csw24.dawg` using `GaddagFactory` (walking `dawgAt` from index 1, verifying 280,887 words, calling `factory.generate()` and `factory.writeIndex(gaddagFile)`).

Compile & run command:
```bash
g++ -O2 -std=c++17 -fPIC /tmp/setup_quackle.cpp \
  -I/home/ubuntu/repos/quackle \
  -I/usr/include/x86_64-linux-gnu/qt5 \
  -I/usr/include/x86_64-linux-gnu/qt5/QtCore \
  /home/ubuntu/repos/quackle/build/quackleio/libquackleio.a \
  /home/ubuntu/repos/quackle/build/libquackle/libquackle.a \
  -lQt5Core -lpthread -o /tmp/setup_quackle \
  && /tmp/setup_quackle \
  && rm -f /tmp/setup_quackle /tmp/setup_quackle.cpp
```

## 4. Launch & Verify

1. Launch Quackle on display `:0` as a background process (`timeout: 0`) with `workdir: /home/ubuntu/repos/quackle/build` (so `../data` resolves automatically):
   ```bash
   DISPLAY=:0 /home/ubuntu/repos/quackle/build/Quackle
   ```
2. Take a screenshot with `computer` and verify:
   - Status bar shows `Collins Offical Scrabble™ Wordlist 2024...`
   - Settings tab shows `Lexicon: csw24`, `Alphabet: english`, `Theme: traditional`, `Board: Standard Scrabble`, and `Lexicon database is up to date.`
3. Because Quackle is a native desktop Qt GUI app (not served over a port), set `suggest_open_desktop=true` on `message_user` when handing off to the user.
