# Changelog

All notable changes to this project will be documented in this file.

## [1.6.2] - 2026-12-09

### Changed
- Picks up game-common 1.26.0: countdowns and timers measure fractions of a
  second (a round ends on time), and in the board zoom several short drags
  add up.

## [1.6.1] - 2026-12-09

### Changed
- Picks up game-common 1.25.0: board zoom with clue bands on every side,
  board refreshes through the screen.
- Thick grid lines from the shared Display setting (title-bar menu →
  Display) now reach the grid lines and the outer border. Thin grid lines
  draw exactly as before.

### Fixed
- A move, undo or the computer's move now repaints the board through the
  screen. It marked only the board widget dirty, which KOReader does not
  repaint (it showed only because the status line repainted the whole screen);
  `test_refresh_spec.lua` checks it.

## [1.6.0] - 2026-12-09

### Added
- "Suggest a move" in the menu, against the computer on your turn: the
  engine looks for your best move at the Hard level (no longer than its own
  Hard move) and frames it on the board without playing it. The next move,
  pass or new game clears it.

### Changed
- Picks up game-common 1.24.0: the shared Display setting (larger text,
  thicker grid lines, landscape controls on the left), Records and Daily
  Challenge solves, board zoom where cells are small.


## [1.5.8] - 2026-12-09

### Changed
- Picks up game-common 1.23.0: timers and play time stop while the reader
  sleeps, and a saved game that can no longer be read offers to start a new
  one instead of keeping the game from opening.

## [1.5.7] - 2026-12-09

### Changed
- Picks up game-common 1.22.1: the category table knows the games released
  on 2026-11-30. No change to this game.

## [1.5.6] - 2026-11-30

### Changed
- Picks up game-common 1.22.0: grid topology and hexagon drawing for the new
  board variants, and the Daily Challenge's board of the day. No change to
  this game.

## [1.5.5] - 2026-11-24

### Fixed
- The computer could play twice after "New game", or play for you after "2
  players" was picked while it was thinking.
- Picks up game-common 1.20.0: a deferred action (timer tick, computer's
  move, card flip) no longer runs once the game is closed or a new game has
  started, and the game is saved a few seconds after a move instead of after
  every one, and at once on close, suspend or power-off.

## [1.5.4] - 2026-11-24

### Changed
- Picks up game-common 1.19.0: with the Dashboard installed, the title bar's
  close icon becomes a house that goes back to it.

## [1.5.3] - 2026-11-24

### Changed
- Picks up game-common 1.18.0: a status line cut off with "…" opens in full
  when tapped, so a long hint can be read.

## [1.5.2] - 2026-11-18

### Changed
- Picks up game-common 1.17.0 (a board redraw fix used by chess, binairo and
  tatami; no change in this game).

## [1.5.1] - 2026-11-12

### Changed
- Picks up game-common 1.16.0: games for two readers (new Two readers
  category) and the shared Start / Join dialog.

## [1.5.0] - 2026-11-05

### Changed
- Easy is really easy now: it still looks two moves ahead but often picks
  a weaker move, and it no longer plays the last 10 moves perfectly. Measured, it now wins about half of its games against a
  player who just takes the best-looking move (it won 88% before).
- Easy and Medium no longer play the same game twice: a line that beat
  them once will not win every time. Medium varies only slightly, which
  makes it a little weaker than before; Hard is unchanged.

## [1.4.2] - 2026-11-04

### Fixed
- A game no longer crashes when an outdated plugin is installed alongside:
  shared modules left behind by an older plugin are replaced by this
  plugin's own copy instead of being used as they are.

## [1.4.1] - 2026-11-04

### Changed
- Uses less memory: the game loads when you open it, not when KOReader
  starts, so it no longer takes memory or startup time while unplayed.

## [1.4.0] - 2026-11-04

### Changed
- Much faster AI: it no longer copies the board for every position it looks
  at, and it tries the most promising moves first. The same depth is
  searched about 30x faster and plays exactly the same moves as before.
- The AI now thinks for at most ~2 s per move on an e-reader (Easy 0.5 s,
  Medium 1 s, Hard 2.2 s). Hard used to take up to several minutes on a
  Kobo on some moves; it now reaches its full depth on about 97% of moves
  within the time limit and one ply less on the rest. The exact endgame
  solve also respects the limit, falling back to the normal search if it
  cannot finish.

## [1.3.3] - 2026-11-03

### Changed
- Picks up game-common 1.11.0: the shared on-screen keyboard (where used)
  gives every key the same letter size, and the no-repeat history helper.

## [1.3.2] - 2026-11-02

### Changed
- Picks up game-common 1.10.0: the shared Tools → Games menu also lists
  the games' new "· multiplayer" entries under Party & quiz.

## [1.3.1] - 2026-11-02

### Changed
- Listed under **Tools → Games**, grouped by category, instead of its own
  entry in the Tools menu (game-common 1.9.1).

## [1.3.0] - 2026-10-30

### Added
- "New game" once the game is over (full board, or neither side can move):
  the action bar shows it in place of Pass, so the next game no longer needs
  the menu.

### Changed
- Redesigned play screen, in line with the other games: a full-width action
  bar, a larger board that fills the available room, and one frame around
  it. The status line reads "8×8 · difficulty · Black to move · Black: n ·
  White: n" and wraps in landscape instead of being cut off.
- Title-bar menu in the same order as every other game, with the current
  values shown: New game (was "New"), "Difficulty: Medium", "Players: 1"
  (was "1 player"), and "Play as: Black" (was "I=Black"). Play as is hidden
  in two-player mode, where it meant nothing.
- New README screenshot.

### Fixed
- The thick board border was notched wherever a grid line crossed it, and
  its right and bottom edges spilled just past the board. The border is now
  drawn last, inside the board.

## [1.2.2] - 2026-10-02

### Fixed
- Aligned `1 player (vs AI)` on "1 joueur (contre l'IA)" and the German `AI is
  thinking...` on "KI denkt nach...". `package.loaded` is keyed by module name
  alone, so every `require("i18n")` on the device resolves to one module and
  the first plugin loaded wins it. Every plugin's `i18n_fr.lua` merges into
  that one shared table, where plugins silently overwrite each other's
  translations. This plugin and chess disagreed on both strings, so whichever
  merged last decided them for both.

## [1.2.1] - 2026-10-01

### Fixed
- Picks up game-common v1.5.0. Play statistics were recorded under a key no
  tool could match: `ReaderUI`/`FileManager:registerModule()` rewrite a plugin
  instance's `name` to `reader<id>` / `filemanager<id>` right after it is
  built, so this game's sessions were split across two rows and neither
  carried its plugin id. Rows written under the old keys are merged back on
  first read. The same release brings the `stopPlugin()` /
  `deletePluginSettings()` hooks KOReader 2026.07 calls when a plugin is
  deleted from the device (PR #15240).

  No change to this plugin's own code -- it inherits all of it from the
  shared library.

## [1.2.0] - 2026-09-30

### Added
- Exact endgame solver. With 10 or fewer empty squares left the AI stops
  evaluating and plays the position out to the last disc, so its choice at the
  end is proven rather than guessed. The threshold is 10 deliberately: at 13
  it plays marginally better but one move took 10.8s on a desktop, against
  0.21s worst case at 10.

### Changed
- The AI wins about two games in three against the previous version, and takes
  half the time per move (0.015s against 0.029s at depth 4). Measured over 60
  games with randomised openings: 38-21 with one draw.

### Fixed
- The root search restarted alpha and beta at their extremes for every
  candidate move, which threw away every cutoff between siblings — most of
  what alpha-beta is for. It now carries the best score found so far into each
  subsequent search.
