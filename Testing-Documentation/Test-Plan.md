# 1.3 Test Plan — Meteor Strike

This page is Group 1's test plan for **Meteor Strike**, our JavaFX typing game where you protect a planet by typing the words on falling asteroids. It says what we test, how, and why we think that is enough.

| Section | What it covers | Technique | How it runs |
|---------|----------------|-----------|-------------|
| [3. Unit Testing](#3-unit-testing) | Each back-end class in `meteorstrike.logic` on its own, plus `Credits` | White box, plus black-box partitions | 277 JUnit 5 tests |
| [4. Integration Testing](#4-integration-testing) | Units joined bottom-up, up to the JavaFX screens | Mostly white box | 15 JUnit + 9 manual |
| [5. Validation Testing](#5-validation-testing) | Each requirement, checked in the finished game | Black box | Manual, backed by JUnit |
| [6. System Testing](#6-system-testing) | The whole game on real machines, Windows first | Black box, non-functional | Manual |

---

## 1. Scope

### 1.1 What we test

The final game: the JavaFX front end (`Main`, `Screens`, `GameScreen`, `GameData`, `Ui`, `Sprites`, `AsteroidSprite`, `TutorialAnims`, `Credits`, `Launcher`) on top of the back end (`meteorstrike.logic`). Everything a player, parent or teacher can reach from the screen is in scope:

* **Main menu:** LOG IN, HIGH SCORES, HOW TO PLAY, PARENT / TEACHER, EXIT, and the credits.
* **Accounts:** create an account, log in and out, show or hide the password, change your own password.
* **Gameplay:** typing to destroy asteroids; points by word length (small 10, medium 50, big 100, × 0.75 / 1 / 1.5 for Easy / Normal / Hardcore; −5 per wrong key); the shield; losing and clearing a level; speed-up; pause, restart and quit.
* **Levels:** the tutorial (needs a login, shield can't break), levels 1–5 (Moon to Titan), unlocking, level select and the three difficulties.
* **Power-ups:** Slow Time (`1`), Grapeshot (`2`) and Mega Blast (`3`), up to 3 of each, plus the free Mega Blast and the guaranteed power-up.
* **Titan fights** at the end of every level.
* **Saving:** autosave after each level, and a save when you exit.
* **High scores:** top ten per level, viewable without logging in.
* **Statistics and settings:** session and lifetime stats, Sound ON/OFF, default difficulty.
* **Parent / teacher mode:** the parent password, the table of all accounts, viewing stats, creating accounts, resetting passwords, stats and high scores, play-time limits and play hours.
* **How to Play:** six animated steps and TRY IT!.
* **Example data:** the `data/` folder we ship with two players and a parent password (VT-29).

### 1.2 Back-end code the game does not use

This code has unit tests only, because no screen reaches it:

| Code | Why it has no GUI test |
|------|------------------------|
| `AccountManager.changeUsername(...)` | Players can change their password (VT-28), but not their username. |
| `Progress.Settings.musicEnabled` | Saved, but there is no music. |
| `Progress.Settings.soundEnabled` | The Sound toggle is saved, but the game **plays no sound** (VT-21). |
| `Statistics.highestLevel`, `Statistics.levelPeakWpm` | Saved, but not shown anywhere. |
| `GameState.MENU`, `Boss.setPosition(...)`, `Planet.setMaxPlanetShield(...)`, `PowerUpInventory.cancelSlowTime()` | Never called by the UI. |

### 1.3 Out of scope

* Pixel-perfect checks of the artwork and animations. We look at them during the system tests.
* Automated GUI testing (such as TestFX). The course doesn't require it, and every screen has manual tests.
* Protecting the `data/` folder from someone who can open it. Passwords are plain JSON on purpose; this is a classroom game.

---

## 2. Approach

### 2.1 White box and black box

We use both, because they catch different bugs.

* **White box** (unit and integration tests): cases come from the code. We cover every branch, guard clause and exception, and the boundaries in the constants: shield 1 → 0, 3 power-up charges, 10 vs 11 high scores, 5 vs 6 password characters, and the day or week roll-over of play-time limits.
* **Black box** (validation and system tests): cases come from the requirements and use cases, not the code. We use equivalence classes (valid or invalid passwords, locked or unlocked levels), boundary values (exactly 10 asteroids, a 1-minute limit) and end-to-end scenarios. Non-functional requirements (Windows, keyboard-only use, bad save files, scaling) are tested here too.

Each case's **Test Category** says which one it uses.

### 2.2 Order

1. **Unit:** every public back-end method, with JUnit 5.
2. **Integration:** bottom-up, with JUnit classes as drivers, then the screens by hand ([section 4](#4-integration-testing)).
3. **Validation:** each requirement through the GUI, the way a user would.
4. **System:** the whole game on Windows 10/11 with JDK 25, then macOS and Linux.

### 2.3 Environment and test data

| Item | Value |
|------|-------|
| Build | Java 25, Maven wrapper (`mvnw` / `mvnw.cmd`) |
| Libraries | JavaFX 25, Gson 2.13.2 |
| Tests | JUnit Jupiter 5.13.4, Surefire 3.5.2 |
| IDE | IntelliJ IDEA (run `Launcher`) |
| Target OS | Windows 10 and 11 (64-bit); also macOS 14+ and Ubuntu 22.04+ |
| Test data | JUnit uses `@TempDir` folders and the word files in `src/test/resources/words/`. Manual tests use the example `data/` folder from the repository (kid1, kid2, parent password `teach`) or start with no `data/` folder when the case says so. Keep a clean copy of the example folder, because playing changes it. |

**How the manual results so far were produced.** Lance ran them on Linux (Ubuntu 24.04, OpenJDK 25.0.5, JavaFX 25) on a 1920×1080 virtual screen. A script sent the key presses and clicks and read the text on screen; for the asteroids it read the game's own objects. No game code was changed for testing. Most manual cases were run on 2026-12-04. The 2026-12-05 code only changed the Exit dialog and added Change Password, so those parts (ST-06, VT-28) and the example data (VT-29) were run again on 2026-12-05. **None of the manual cases has been run on Windows yet.**

### 2.4 Entry and exit criteria

* **Entry:** the code compiles, `mvnw test` runs and the game starts.
* **Exit:** all JUnit tests pass; every case has been run on the final build; no must-have requirement fails (a known minor failure needs a remark); at least one Windows system test passes.

### 2.5 Recording results

Every case uses the course template. Whoever runs a case fills in Date Run, Pass/Fail, Test Results and Remarks, and puts their name in Remarks. A failure gets an issue number. Requirement numbers (FR 8, NFR 26, …) come from the code's Javadoc where it names them; otherwise the requirement is named by feature.

---

## 3. Unit Testing

### Approach

Unit tests check each class in `meteorstrike.logic` on its own. That package holds all of the game's rules: gameplay (`GameLoop`, `Asteroid`, `AsteroidSize`, `Planet`, `Score`, `Level`, `Difficulty`, `Boss`, `PowerUpInventory`, `WordBank`), accounts and parental controls (`AccountManager`, `Credentials`, `PlayWindow`, `GlobalSettings`), player data (`Progress`, `Statistics`, `HighScoreBoard`, `HighScoreEntry`, `Account`) and saving (`JsonDataRepository`, `LevelSaver`). We kept JavaFX out of these classes on purpose. The screen only passes the frame time to `GameLoop.tick(double)` and each key to `GameLoop.handleKey(char)`, so every rule can be tested quickly without opening a window. `Credits` is the one UI class with a unit test; it has no JavaFX either, so `CreditsTest` can check the credit text.

We tested every important public method: constructors (including bad arguments), anything that changes state, and anything the screens rely on. Getters are checked along the way, and the small types (`PowerUp`, `GameState`, `LevelSummary`) through the classes that use them. The other JavaFX classes need a running window and someone looking at it, so they are tested by hand in sections 4–6.

The tests use JUnit 5 (Jupiter 5.13.4), run by Maven Surefire. `@BeforeEach` gives each test a fresh object, `@TempDir` gives the saving tests a throwaway folder so they write real JSON without touching anyone's `data/`, `assertThrows` checks the guard clauses, and `assertEquals` with a delta compares speeds, WPM and multipliers. To make results repeatable, `GameLoop` takes a seeded `Random` (and one test uses a `Random` that never rolls a power-up, to prove the guaranteed one), `WordBank` loads small word files from `src/test/resources/words/` (including deliberately broken ones), and the date and time rules take a fixed `LocalDate` or `LocalTime` instead of reading the clock.

**White box.** At least one test per branch. For example:

* `GameLoop.checkWinOrLose`: losing is checked before winning, and the goal → titan → cleared path;
* `GameLoop.typeLetter`: no target, wrong letter, word finished, Grapeshot armed, titan fight;
* `GameLoop.updatePityMegaBlast`: every condition for the free Mega Blast;
* `WordBank.getRandomWord`: the no-repeat loop still ends when every word is recent.

**Boundaries.** Shield 1 → 0 and below 0; word length 5/6 and 8/9; the 3-charge and on-screen caps; 10 high scores; levels −1 and 6; the first and last minute of play hours and windows past midnight; WPM before 1 s; the score floor at 0; day 1 and day 7 of a play-time period; the titan's attack just before and after 10 s.

**Black box.** One value from each equivalence class: valid and invalid passwords, safe and Windows-invalid usernames, existing and missing accounts, tutorial and titan levels, the three difficulties, good and bad typed times, parent and player callers. Some tests load the example JSON from our design document and check the saved field names. Corrupt files are written on purpose to check that the game falls back to defaults instead of crashing (NFR 26).

Every bug we fix gets a regression test first, and all tests must pass before a merge into `main`.

### How to run

```bash
./mvnw test
```

```bash
mvnw.cmd test
```

To run with coverage in IntelliJ, right-click `src/test/java` and choose **Run 'All Tests' with Coverage**.

### Test classes

| Test class | Class under test | Tests | What is covered (main white-box / boundary cases) |
|------------|------------------|-------|---------------------------------------------------|
| `AsteroidTest` | `Asteroid` | 4 | Falling, typing progress, redirect reaching its target, empty word rejected |
| `AsteroidScoringTest` | `AsteroidSize`, `Difficulty`, `Score`, `GameLoop` | 4 | Size from word length (5/6 and 8/9 boundaries), point multipliers 0.75/1.0/1.5, rounding, the loop uses both |
| `PlanetTest` | `Planet` | 15 | Full shield at start, damage, shield 1 → 0 boundary, clamping at 0, setters, invalid max/shield/damage |
| `ScoreTest` | `Score` | 11 | 10/50/100 points, −5 penalty, floor at 0, WPM = (chars/5)/min, WPM is 0 before 1 s, accuracy %, summary, reset |
| `LevelTest` | `Level` | 17 | Settings for each level, tutorial = 0 with no titan, a titan on levels 1–5, tier 4 on level 5, multipliers, on-screen cap and minimum by difficulty, power-up chance, free Mega Blast off only on Hardcore, out-of-range levels |
| `BossTest` | `Boss` | 18 | A named titan per level, WPM targets (level + 12), Normal halfway between Easy and Hardcore, health from the target WPM, invalid arguments, attack cooldown, damage clamp at 0, health fraction, reset |
| `PowerUpInventoryTest` | `PowerUpInventory` | 15 | Collect up to 3, NONE/null ignored, use spends a charge, Slow Time timer starts, runs, restarts and can be cancelled, key mapping 1/2/3, reset |
| `WordBankTest` | `WordBank` | 15 | Tiers, lowercase words, blank lines, missing or malformed files, invalid tier, no repeat within 20 words, duplicates do not hang |
| `GameLoopTest` | `GameLoop` | 55 | Spawning, on-screen cap and minimum, falling, targeting, upper case, damage, game over, clear after the titan, pause and the `0` key, every power-up, Grapeshot area blast, free Mega Blast, guaranteed power-up, titan fight, tutorial, speed-up, restart |
| `CredentialsTest` | `Credentials` | 11 | Password check, play-time limit, daily and weekly roll-over, JSON field names, old JSON defaults to DAILY |
| `PlayWindowTest` | `PlayWindow`, `Credentials`, `AccountManager` | 10 | Window boundaries, over midnight, parsing typed times, bad times, formatting, saved per account, parent only |
| `GlobalSettingsTest` | `GlobalSettings` | 5 | No password by default, verify or reject, JSON from the design doc |
| `ProgressTest` | `Progress` | 7 | Defaults, unlocking the next level, best-score rule, difficulty, JSON from the design doc |
| `StatisticsTest` | `Statistics` | 7 | Time-weighted average WPM and accuracy, peak WPM, no divide-by-zero, counters, reset |
| `HighScoreEntryTest` | `HighScoreEntry` | 1 | Constructor and getters |
| `HighScoreBoardTest` | `HighScoreBoard` | 10 | Sorted highest first, top-ten trimming, separate levels, reset to defaults, defensive copy, rename, a player's best on the table |
| `AccountTest` | `Account` | 1 | Getters return the same parts |
| `JsonDataRepositoryTest` | `JsonDataRepository` | 20 | Save and load round trips, three files per account, case-insensitive names, unsafe or Windows-invalid names, rename, corrupt files |
| `AccountManagerTest` | `AccountManager` | 34 | Create and login, password rules, duplicates, parental password override and rules, parent-only actions, parent manages every account, statistics reset clears best scores, play-time limits, changing your own password (with the parent password when needed), change username (back-end only) |
| `LevelSaverTest` | `LevelSaver` | 11 | Unlock on clear, no unlock on loss, replay, max level, statistics, high-score rule (best on the table), score shows after a reset, tutorial, preconditions |
| `CreditsTest` | `Credits` (UI package, no JavaFX) | 6 | Team line, term, course line, all five developers by full name, "A, B and C" joining |
| **Total** |  | **277** |  |

### Latest run

| Date run | Environment | Result |
|----------|-------------|--------|
| 2026-12-04 | `mvnw clean test`, Linux, OpenJDK 25.0.5 | 274 of 274 passed |
| 2026-12-05 | Newest code (adds Change Password): `mvnw clean test`, Linux, OpenJDK 25.0.5 | **277 of 277 passed**, BUILD SUCCESS, no `data/` folder left behind |

> Add a row after running `mvnw.cmd test` on Windows.

### Methods tested only indirectly

* **`Asteroid`:** `hasReachedPlanet`, `setSpeedMultiplier`, `getSpeedMultiplier`, `distanceTo` and `resetTyping` run in every `GameLoopTest` that moves asteroids or uses a power-up.
* **`PowerUp`:** `canSpawnOn`, `isTimed` and `getSpeedFactor` run in `PowerUpInventoryTest` and `GameLoopTest.canUsePowerUpRules`.
* **`Planet`:** `reset` runs in `GameLoopTest.restartResetsEverything`.
* **`GameData`:** part of the UI, so it is covered by the manual tests IT-16 to IT-24.

---

## 4. Integration Testing

### Strategy: bottom-up integration

We built and unit tested the model classes first, while the screens were still being designed, so bottom-up was the natural order: each new layer was joined to layers that already worked.

```
Layer 4  JavaFX screens        Main, Screens, GameScreen, Ui, Sprites, AsteroidSprite, TutorialAnims
                                        │  (manual tests IT-16 … IT-24)
Layer 3  UI ↔ back-end bridge   GameData  (owns the repository, AccountManager, LevelSaver, WordBank)
                                        │
Layer 2  Subsystems             GameLoop (game engine)        AccountManager → LevelSaver
                                        │  (JUnit drivers IT-01 … IT-15)
Layer 1  Model / persistence    Asteroid, AsteroidSize, Planet, Credentials, PlayWindow, Progress,
                                Score, Difficulty, Level, Boss, Statistics, HighScoreBoard,
                                PowerUpInventory, WordBank     GlobalSettings, JsonDataRepository
```

**How each step was done:**

1. **Model → game engine (IT-01 to IT-07, IT-15).** `GameLoopTest` and `AsteroidScoringTest` are the drivers. They build real `Level`, `Planet` and `WordBank` objects and call `tick()` and `handleKey()` the way the screen does. No stubs are needed because everything underneath is real and already tested. A seeded `Random` and a fixed word file keep the results repeatable.
2. **Model → saving (IT-08 to IT-14).** The data classes are joined to `JsonDataRepository`, then `AccountManager`, then `LevelSaver`, and finally `LevelSaver` to a real `GameLoop`. The drivers (`AccountManagerTest`, `PlayWindowTest`, `LevelSaverTest`, `JsonDataRepositoryTest`) work in a `@TempDir`, so real files are written and read back.
3. **Back end → `GameData` → screens (IT-16 to IT-24).** Added last, with the tester as the driver: use one connection at a time, then check the screen and the JSON files in `data/`.

Because everything below has already passed, a bug found in a manual UI test is almost always in `GameData` or the screen itself.

---

### Automated integration tests (JUnit drivers)

#### IT-01

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**IT-01: Typing input → GameLoop → Asteroid → Score**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

Checks that a key passed to `GameLoop.handleKey` locks onto the right `Asteroid`, advances its typed count and destroys it when the word is finished, and that `Score` records the points and keystrokes.
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Driver builds `GameLoop(Level 1, NORMAL, WordBank(test_words), Planet, 800, 500, Random(42))`.<br>2. `tick()` until an asteroid spawns.<br>3. Type its first letter and check that `getTarget()` is that asteroid.<br>4. Type the rest of the word.<br>5. Type the same word in upper case on a new asteroid.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

Unit tests for `Asteroid`, `Score`, `Level` and `WordBank` pass.
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

The target is locked on the first letter. The asteroid is removed when the word is finished, `Score.getAsteroidsDestroyed()` = 1 and the score goes up by that asteroid's points. Upper-case letters count as correct.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Integration test (white box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>FR 3 (type to destroy asteroids), FR 80–82 (points by size)</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Automated: `GameLoopTest.firstLetterLocksTarget`, `typingWordDestroysAsteroid`, `upperCaseCounts`
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-05</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

`mvnw clean test` on the newest code: 277 of 277 tests passed.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance.</td>
</tr>
</table>

#### IT-02

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**IT-02: GameLoop spawning with Level and WordBank**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

Checks that `GameLoop` spawns asteroids at the `Level` spawn rate with words from the level's `WordBank` tier, inside the screen margins, never more than the level's on-screen cap, and no more than are needed to reach the goal. Also checks the tutorial word and the minimum number kept on screen on Hardcore.
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Build a level-1 loop, tick 0.01 s, then one spawn interval. Count the asteroids.<br>2. Tick 50 × 0.05 s, resetting the planet each time. Count the asteroids.<br>3. Check every asteroid's x is within `[SPAWN_MARGIN, width − SPAWN_MARGIN]`.<br>4. Fill the screen to the cap, then destroy one asteroid.<br>5. Compare the first frame on Easy and on Hardcore.<br>6. Build a level-0 loop and check the word.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>IT-01 passes.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

1: 1 asteroid after the first frame and 2 after one interval. 2: never more than `getRequiredAsteroids()`. 3: every x is inside the margins. 4: spawning stops at the cap and starts again when there is room; Hardcore allows one more on screen. 5: Easy has 1 asteroid, Hardcore starts with its minimum (3). 6: the tutorial word is `"asteroid"`.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Integration test (white box: spawn loop and its boundary)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Level settings (spawn rate, on-screen cap, required asteroids, word tier); difficulty; FR 51 (tutorial)</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Automated: `GameLoopTest.spawnsAsteroidsOverTime`, `stopsSpawningAtRequiredCount`, `spawnsInsideScreen`, `spawningStopsAtOnScreenCap`, `spawningResumesWhenThereIsRoom`, `hardcoreAllowsOneMoreOnScreen`, `hardcoreKeepsMinimumOnScreen`, `tutorialUsesTutorialWord`
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-05</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

`mvnw clean test` on the newest code: 277 of 277 tests passed.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance.</td>
</tr>
</table>

#### IT-03

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**IT-03: GameLoop → Planet damage and game over**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

Checks that an asteroid reaching `planetY` damages the `Planet` shield and is removed, that the state becomes `GAME_OVER` when the shield reaches 0, and that the tutorial planet takes no damage.
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Level 1 with `Planet(3)`: tick until the first asteroid reaches the planet line.<br>2. Keep ticking without typing until the shield is 0.<br>3. Repeat on level 0.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

`PlanetTest` passes.
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

The shield goes down by `AsteroidSize.getDamage()` (1) per hit. The state is `GAME_OVER` at shield 0, even if the same frame would also reach the goal (losing is checked first). On level 0 the shield stays full and the state stays `PLAYING`.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Integration test (white box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>FR 3, FR 13 (game over when the shield is gone), FR 51 (tutorial cannot be lost)</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Automated: `GameLoopTest.asteroidHitDamagesPlanet`, `gameOverWhenShieldGone`, `tutorialPlanetTakesNoDamage`
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-05</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

`mvnw clean test` on the newest code: 277 of 277 tests passed.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance.</td>
</tr>
</table>

#### IT-04

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**IT-04: Level and Difficulty → asteroid speed and speed-up**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

Checks that `GameLoop` takes the fall speed from `Level.getBaseSpeed()` × `Level.getDifficultyMultiplier(difficulty)` (1.0 on every difficulty in this build), and that the level speeds up by 2% per destroyed asteroid, up to 20%. During a titan fight, new asteroids fall 15% faster and spawn more often.
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Build a level-1 loop on HARDCORE and read `getAsteroidSpeed()`.<br>2. On NORMAL, destroy an asteroid and compare `getCurrentAsteroidSpeed()` and `getCurrentSpawnInterval()` before and after. Then add 100 destroyed asteroids.<br>3. Start a titan fight and compare speed and spawn interval with the same loop before the fight.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

`LevelTest` passes.
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

1: Hardcore speed = level-1 base speed × 1.0 (25 px/s). 2: speed rises and the interval falls after the first asteroid; `getRampMultiplier()` stops at 1.2. 3: in the fight, speed × 1.15 and interval × 0.6.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Integration test (white box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Difficulty selection; FR 4 (the level gets harder as it goes on)</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Automated: `GameLoopTest.speedUsesDifficulty`, `levelSpeedsUpAsAsteroidsAreDestroyed`, `asteroidsMoveDown`, `bossFightAsteroidsFallFaster`, `bossFightSpawnsFaster`; `LevelTest.difficultyMultipliersAreCorrect`, `onScreenCapByDifficulty`, `minOnScreenByDifficulty`
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-05</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

`mvnw clean test` on the newest code: 277 of 277 tests passed.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance.</td>
</tr>
</table>

#### IT-05

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**IT-05: GameLoop :left_right_arrow: PowerUpInventory :left_right_arrow: Asteroid**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

Checks that keys 1, 2 and 3 use the matching charge from `PowerUpInventory` and that the effect reaches the asteroids. Slow Time multiplies falling speed by 0.4 for 5 s. Grapeshot arms an area blast: the next word typed also destroys every asteroid within 150 px of it. Mega Blast destroys every falling asteroid. Power-ups carried by destroyed asteroids are collected. Also checks the free Mega Blast and the guaranteed power-up.
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Press 1, 2 and 3 with no charges.<br>2. Give a Mega Blast charge, spawn several asteroids, press 3.<br>3. Give Slow Time, press 1, compare movement, then tick past 5 s.<br>4. Give Grapeshot on level 1, press 2 twice, then type an asteroid that has others near it.<br>5. Let the screen fill on level 1 without typing (Easy, Normal, Hardcore, tutorial).<br>6. Play levels 1–3 with a `Random` that never rolls a power-up.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

`PowerUpInventoryTest` and IT-01 pass.
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

1: nothing happens and `false` is returned. 2: the screen is empty, the score goes up, carried power-ups are collected and `getPowerUpsUsed()` = 1. 3: falling asteroids move at 40% speed, then full speed again. 4: the second press is refused without spending a charge; typing the word destroys every asteroid within 150 px and records the blast position. 5: one free Mega Blast when the screen is nearly full, then a 20 s cooldown; none on Hardcore, in the tutorial, or when the player already has one. 6: each level still gets a power-up by the time half its asteroids have spawned.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>

Integration test (white box: every branch of `activatePowerUp`)
</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>FR 9 (power-up effects), FR 10 (earn power-ups), FR 14</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Automated: `GameLoopTest.powerUpKeyWithoutChargeDoesNothing`, `megaBlastClearsScreen`, `megaBlastCollectsPowerUps`, `slowTimeSlowsAsteroids`, `slowTimeWearsOff`, `grapeshotArmsOnNormalLevel`, `grapeshotNotSpentTwice`, `grapeshotDestroysAsteroidsNearTypedOne`, `grapeshotCollectsPowerUps`, `grapeshotRecordsBlastPosition`, `canUsePowerUpRules`, `pityMegaBlastWhenScreenNearlyFull`, `pityMegaBlastHasCooldown`, `noPityMegaBlastWhenPlayerHasOne`, `noPityMegaBlastInTutorial`, `noPityMegaBlastOnHardcore`, `pityThresholdIsAboveMinimum`, `everyLevelGetsAtLeastOnePowerUp`, `tutorialHasNoForcedPowerUp`
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-05</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

`mvnw clean test` on the newest code: 277 of 277 tests passed.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance.</td>
</tr>
</table>

#### IT-06

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**IT-06: GameLoop :left_right_arrow: Boss (a titan on every level)**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

Checks the titan fight that ends every level from 1 to 5. Reaching the level's asteroid goal starts the fight instead of clearing the level. Typed asteroids fly at the `Boss` and take 1 HP per letter. The titan attacks the `Planet` every 10 s for 1 bar. Slow Time and Mega Blast leave asteroids that are already flying at the titan alone. Defeating the titan clears the level.
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Build each level 0–5 and check whether it has a titan.<br>2. Build level-5 loops on NORMAL, MEDIUM and HARDCORE and read the titan's health.<br>3. Destroy the goal number of asteroids and tick.<br>4. Type an asteroid and tick until it reaches the titan.<br>5. Tick 10 s without typing.<br>6. In the fight, use Slow Time, Grapeshot and Mega Blast.<br>7. Bring the titan to 0 HP. Also play a whole level 1 to the end.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

`BossTest` and IT-05 pass.
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

1: levels 1–5 have a titan, the tutorial does not. 2: health = `Boss.getStartingHealthFor(5, difficulty)` and Hardcore \> Easy. 3: `isBossFightActive()` is true and the state is still `PLAYING`; at least 3 asteroids are kept on screen. 4: titan HP drops by the word's length. 5: the shield drops by 1 just after 10 s. 6: thrown asteroids keep full speed and are not destroyed by Mega Blast; Grapeshot sends nearby asteroids at the titan. 7: `LEVEL_CLEARED`, `isBossDefeated()` is true; on level 1 the fight starts at exactly 10 destroyed asteroids.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Integration test (white box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>FR 14, FR 119 (titan after the goal), FR 120, FR 123 (titan attacks), FR 124 (defeat clears the level)</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Automated: `GameLoopTest.everyLevelHasATitanExceptTutorial`, `bossHealthByDifficulty`, `thresholdStartsBossFight`, `typedAsteroidDamagesBoss`, `bossAttacksPlanet`, `bossFightKeepsAsteroidsOnScreen`, `slowTimeWorksOnBossLevelBeforeFight`, `slowTimeWorksDuringBossFight`, `slowTimeSparesAsteroidsFlyingAtBoss`, `megaBlastSparesAsteroidsFlyingAtBoss`, `grapeshotRedirectsNearbyAsteroidsInBossFight`, `beatingBossClearsLevel`, `levelClearedAfterRequiredAsteroidsAndTitan`; `BossTest` (18 tests: titan names, WPM targets, health, attack timer)
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-05</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

`mvnw clean test` on the newest code: 277 of 277 tests passed.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance.</td>
</tr>
</table>

#### IT-07

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**IT-07: GameLoop pause, resume and restart across all parts**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

Checks that pausing stops the whole loop: asteroids stop moving and typed letters are ignored. Also checks that `0` toggles the pause, and that `restart()` resets the asteroid list, Score and Planet together.
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Spawn an asteroid, `pause()`, tick 1 s, and compare its y position. Type its first letter.<br>2. `resume()`. Press `0` twice.<br>3. Destroy one asteroid, damage the planet by 2, then call `restart()`.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>IT-01 to IT-06 pass.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

Step 1: the y position does not change and `handleKey` returns `false`. Step 2: the state goes `PLAYING` → `PAUSED` → `PLAYING`. Step 3: no asteroids, score 0, shield full (3), state `PLAYING`.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Integration test (white box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>FR 23 (pause and resume)</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Automated: `GameLoopTest.pauseStopsTheLoop`, `zeroKeyTogglesPause`, `restartResetsEverything`, `startsPlayingAndEmpty`
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-05</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

`mvnw clean test` on the newest code: 277 of 277 tests passed.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

Tester: Lance. Not yet asserted: that paused time is left out of `Score` elapsed time. `restartResetsEverything` checks the asteroid list, score, planet and state; power-up charges and titan health are reset by `restart()` but not asserted.
</td>
</tr>
</table>

#### IT-08

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**IT-08: AccountManager :left_right_arrow: JsonDataRepository (create, log in, save)**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

Checks that an account created through `AccountManager` is written as three JSON files by `JsonDataRepository`, that it can then be loaded to log in, and that progress and play time saved through `AccountManager` come back on the next login.
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. `createAccount("kid", "typ!ng#1")`, then `login`.<br>2. Change progress, `saveCurrentProgress()`, `logout`, `login`, and compare.<br>3. `addPlayTime(...)`, log out and back in, and read the play time.<br>4. Try a duplicate name, an invalid name and a bad password.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

`JsonDataRepositoryTest` and `CredentialsTest` pass. `@TempDir` is used as the data folder.
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

`data/players/kid/credentials.json`, `progress.json` and `statistics.json` exist. Login works. The saved values survive logging out and in. Duplicate, invalid and weak-password attempts return `false`.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Integration test (white box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Account creation and login; password rules</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Automated: AccountManagerTest.createAccountThenLogin, saveCurrentProgressPersists, playTimeIsSavedBetweenLogins, createDuplicateUsernameFails, createInvalidUsernameFails, passwordRulesEnforced, logoutClearsEverything, changeOwnPasswordReportsEachProblem</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-05</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

`mvnw clean test` on the newest code: 277 of 277 tests passed.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance.</td>
</tr>
</table>

#### IT-09

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**IT-09: AccountManager :left_right_arrow: GlobalSettings :left_right_arrow: repository (parent mode)**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

Checks the parental-password flow from start to finish. It is set once and saved in `settings.json`. After that, creating an account needs a parent, parent-only actions throw for players, and a parent can manage **every** account (including ones created without the parental box). Editing the logged-in child keeps their unsaved progress, and resetting statistics also clears the child's best scores. A player with parental controls needs the parent password to change their own password, and typing it does not unlock parent mode.
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. `setupParentalPassword("teach")`, then reload the settings from disk.<br>2. `createAccount` without a parent, then with a parent.<br>3. Call `resetPassword`, `resetStatistics`, `setPlayTimeLimit` and `getAllAccounts` as a player, then as a parent.<br>4. As a parent, edit an account created without parental controls.<br>5. Log in a child with unsaved progress, then a parent changes that child.<br>6. Log the parent out while a player stays logged in.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>IT-08 passes.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

1: the password survives a reload. 2: fails without a parent, works with one. 3: player calls throw `IllegalStateException`; the parent sees every account. 4: the edit works. 5: the child's unsaved progress is kept; `resetStatistics` clears the level best scores but keeps level progress. 6: the player is still logged in.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Integration test (white box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Parental controls; play-time limits</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Automated: `AccountManagerTest.createNeedsParentOnceParentalPasswordSet`, `parentalControlsNeedParentalPassword`, `parentalPasswordOnlyChangedByParent`, `parentalPasswordNeededToCreateButNotForUntickedPlayer`, `parentOnlyActionsBlockedForPlayers`, `parentCanResetPassword`, `parentCanEditAccountWithoutOwnParentalControls`, `parentEditKeepsUnsavedProgress`, `resetStatisticsClearsLevelBestScores`, `parentSeesEveryAccount`, `parentalPasswordLogsIntoAnyAccount`, `logoutParentKeepsPlayerLoggedIn`, `dailyPlayTimeLimit`, `weeklyPlayTimeLimit`, `playTimeLimitCanBeTurnedOff`, controlledPlayerChangesOwnPasswordWithParentPassword, uncontrolledPlayerChangesOwnPasswordWithoutParent
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-05</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

`mvnw clean test` on the newest code: 277 of 277 tests passed.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance.</td>
</tr>
</table>

#### IT-10

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**IT-10: AccountManager :left_right_arrow: HighScoreBoard :left_right_arrow: repository**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

Checks that high-score changes made through `AccountManager` are saved to `highscores.json`: a parent's reset restores the default developer scores, and a username change renames that player's entries.
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Save a board with defaults and player scores. As a parent, call `resetGlobalHighScores()` and reload.<br>2. A player with scores calls `changeUsername`, then reload the board.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

`HighScoreBoardTest` passes.
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>Only the default scores remain after the reset. The player's entries appear under the new name.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Integration test (white box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>High scores; parent can reset high scores</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Automated: `AccountManagerTest.parentCanResetGlobalHighScores`, `changeUsernameUpdatesHighScores`
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-05</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

`mvnw clean test` on the newest code: 277 of 277 tests passed.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

Tester: Lance. `changeUsername` is back-end only (no UI). It is included here because it connects three components.
</td>
</tr>
</table>

#### IT-11

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**IT-11: LevelSaver → Progress, Statistics, HighScoreBoard, AccountManager**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

Checks that one call to `LevelSaver.saveLevelResult(...)` updates all the parts it connects: lifetime `Statistics`, `Progress` (best score, unlock), the global `HighScoreBoard` and play time, each saved through `AccountManager` and `JsonDataRepository`. A score goes on the board only if it beats that player's best **on the board**, so a player whose scores were reset can get back on.
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Log in "pilot". Save a cleared level 1 with score 500.<br>2. Save a lost level 1 with score 300.<br>3. Save a cleared level 1 while `currentLevel` = 3.<br>4. Save a cleared level 5.<br>5. Save two scores and read the board.<br>6. A parent resets the high scores; save a score lower than the player's old best.<br>7. Reload everything from disk and compare.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>IT-08 and IT-10 pass.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

1: `currentLevel` = 2, level 1 completed, best 500. 2: no unlock, best stays 500. 3: current level not moved back. 4: current level stays 5. 5: only a new best for that player is added. 6: the score appears on the reset board. 7: statistics show WPM, accuracy, errors, words and time.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Integration test (white box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>FR 8, FR 76, FR 78, FR 83, FR 84, FR 102–108</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Automated: `LevelSaverTest.clearingLevelUnlocksNextAndSaves`, `losingLevelDoesNotUnlock`, `replayingEarlierLevelKeepsCurrentLevel`, `lastLevelDoesNotGoPastMax`, `statisticsAreUpdated`, `onlyPersonalBestsGoOnHighScoreTable`, `scoreShowsAfterParentResetsHighScores`; `HighScoreBoardTest.bestScoreComesFromTheTable`
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-05</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

`mvnw clean test` on the newest code: 277 of 277 tests passed.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance.</td>
</tr>
</table>

#### IT-12

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**IT-12: GameLoop → LevelSaver (game engine to persistence)**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

Connects the two layer-2 subsystems: a real `GameLoop` that has ended is passed to `LevelSaver.saveLevelResult(GameLoop)`. Checks that the summary, cleared flag, power-ups used and boss flag are read correctly, and that the preconditions are enforced.
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Play a seeded level-1 loop to `LEVEL_CLEARED` and save it.<br>2. Try to save a loop that is still `PLAYING`.<br>3. Save a tutorial result.<br>4. Save with nobody logged in.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>IT-07 and IT-11 pass.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

Step 1: returns `true` and the saved progress shows level 1 cleared. Step 2: throws `IllegalStateException`. Step 3: returns `false` and nothing changes. Step 4: throws `IllegalStateException`.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Integration test (white box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>FR 76–78 (autosave after a level), FR 51 (tutorial saves nothing)</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Automated: `LevelSaverTest.savesFromGameLoop`, `runningLevelCannotBeSaved`, `tutorialSavesNothing`, `needsLoggedInPlayer`
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-05</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

`mvnw clean test` on the newest code: 277 of 277 tests passed.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance.</td>
</tr>
</table>

#### IT-13

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**IT-13: Model classes :left_right_arrow: JSON file format (Gson)**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

Checks that the model classes and `JsonDataRepository` agree on the file layout in the design document. The example JSON in the design document loads correctly, saved field names match it, unsafe or Windows-invalid usernames are rejected before any file is touched, and corrupt files fall back to defaults instead of crashing.
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Load the design-document JSON examples into `Progress`, `HighScoreBoard` and `GlobalSettings`.<br>2. Save `Credentials` and inspect the field names.<br>3. Save, load and rename accounts. Check case-insensitive lookup.<br>4. Use the usernames `"../x"`, `"a:b"` and `"a*b"`.<br>5. Write invalid JSON to `credentials.json` and `highscores.json`, then load them.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>Unit tests for the model classes pass.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

The examples load with the correct values. The field names match the design document. Lookup ignores case. Unsafe names throw `IllegalArgumentException`. A corrupt account loads as `null` and a corrupt board loads empty, with no exception.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Integration test (white box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>NFR 14 (Windows-safe file names), NFR 26 (no crash on bad data), file format from the design document</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Automated: `ProgressTest.loadsExampleJsonFromDesignDoc`, `HighScoreBoardTest.loadsExampleJsonFromDesignDoc`, `GlobalSettingsTest.loadsExampleJsonFromDesignDoc`, `CredentialsTest.jsonFieldNamesMatchFileFormat`, `CredentialsTest.oldJsonDefaultsToDaily`, `JsonDataRepositoryTest` (all 20 tests)
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-05</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

`mvnw clean test` on the newest code: 277 of 277 tests passed.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance.</td>
</tr>
</table>

---

#### IT-14

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**IT-14: PlayWindow :left_right_arrow: Credentials :left_right_arrow: AccountManager :left_right_arrow: repository (play hours)**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

Checks the time-of-day play window from the parser up to the saved file. `PlayWindow` reads times a parent types, decides whether a time is inside the window (including windows that cross midnight), is stored in `Credentials`, and is set by `AccountManager.setPlayWindow` (parent only) and checked by `isOutsidePlayWindow`.
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Build 4 PM–8 PM and check 3:59 PM, 4:00 PM, 7:59 PM and 8:00 PM.<br>2. Build 8 PM–7 AM and check 11 PM, 3 AM, 7 AM and noon.<br>3. Parse `16:00`, `4 PM`, `4pm`, `4:30 p.m.`, and the bad inputs `abc`, `25:00`, `13 PM`, blank.<br>4. Build a window with the same start and end.<br>5. As a parent set kid's window, reload the account from disk, log in as kid and call `isOutsidePlayWindow(time)`.<br>6. Call `setPlayWindow` as a player.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

None (JUnit, `@TempDir`).
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

1: 4:00 PM and 7:59 PM allowed; 3:59 PM and 8:00 PM refused. 2: 11 PM and 3 AM allowed; 7 AM and noon refused. 3: the good inputs parse; the bad ones throw `IllegalArgumentException` with a message a parent can read. 4: throws. 5: the window survives the reload and is applied. 6: throws `IllegalStateException`. A player with no window can play at any time.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Integration (white box, boundary values)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Parental controls: allowed play hours</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Automated: `PlayWindowTest` (all 10 tests: `daytimeWindowBoundaries`, `overnightWindowCrossesMidnight`, `secondsAreIgnored`, `invalidWindowsAreRefused`, `parsesTypedTimes`, `rejectsBadTimes`, `formatsForPeople`, `credentialsWithoutWindowAllowAnyTime`, `parentSetsWindowAndItIsSaved`, `playersCannotSetWindow`)
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-05</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

`mvnw clean test` on the newest code: 277 of 277 tests passed.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

Tester: Lance. New in this version (play hours). Checked by `PlayWindowTest` (10 tests) and the play-hours tests in `AccountManagerTest`.
</td>
</tr>
</table>

#### IT-15

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**IT-15: Difficulty and AsteroidSize → Score → GameLoop (points)**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

Checks how points are worked out across three classes. `AsteroidSize.forWord` picks the size from the word's length (1–5 letters small, 6–8 medium, 9+ big). `Score` multiplies the size's points by the difficulty's point multiplier (Easy 0.75, Normal 1.0, Hardcore 1.5) and rounds. `GameLoop` creates its `Score` with the chosen difficulty and gives each spawned asteroid the size for its word.
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Call `forWord` with words of 1, 5, 6, 8, 9 and 12 letters, and with `null`.<br>2. Read each difficulty's multiplier.<br>3. Award a small, medium and big asteroid with each multiplier, then a wrong key.<br>4. Build a `GameLoop` on each difficulty, type an asteroid, and compare its size with its word and the points with the multiplier.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>None (JUnit).</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

1: small, small, medium, medium, big, big; `null` throws. 2: 0.75, 1.0, 1.5. 3: Easy 8/38/75, Normal 10/50/100, Hardcore 15/75/150; the −5 penalty is not multiplied. 4: each asteroid's size matches its word length and the score rises by the multiplied points.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Integration (white box, boundary values)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>FR 80–82 (points by size), difficulty selection</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Automated: `AsteroidScoringTest.sizeComesFromWordLength`, `difficultyPointMultipliers`, `scoreAppliesMultiplier`, `gameLoopUsesDifficultyAndWordLength`; `ScoreTest`
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-05</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

`mvnw clean test` on the newest code: 277 of 277 tests passed.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

Tester: Lance. New in this version (size by word length and difficulty multipliers). Checked by `AsteroidScoringTest`, `ScoreTest` and `GameLoopTest`.
</td>
</tr>
</table>

### Manual integration tests (UI layer)

Start the game with `mvnw.cmd javafx:run` (or `./mvnw javafx:run`) from the project folder. After each test, check the screen and the files in `data/`.

#### IT-16

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**IT-16: Main start-up → GameData.init → repository and WordBank → main menu**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

Checks that when the window opens, `GameData.init()` creates the `JsonDataRepository` (and the `data/players` folder), the `AccountManager`, the `LevelSaver` and the `WordBank`, which loads `/words/words.txt` from the classpath. Then the main menu (the first screen, before anyone logs in) is shown.
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Move the example `data/` folder out of the project folder (put it back afterwards).<br>2. Start the game.<br>3. Look at the window and the project folder.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

The project builds. No `data/` folder in the project folder.
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

The window title is "METEOR STRIKE" and the window is 16:9 (1920×1080 or smaller). The main menu shows the logo, "Type fast. Save your planet.", the CREDITS card, and LOG IN, HIGH SCORES, HOW TO PLAY, PARENT / TEACHER and EXIT. `data/players/` now exists. No exception appears in the console.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Integration test (black box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Start-up / save folder</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Manual</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

Started with no `data/` folder. Window title 'METEOR STRIKE', 1728×972 (16:9, scaled to fit the 1920×1080 screen) at 96,36, minimum size 640×360. The main menu was the first screen: logo, 'Type fast. Save your planet.', the CREDITS card and LOG IN, HIGH SCORES, HOW TO PLAY, PARENT / TEACHER and EXIT. `data/players/` was created. No exception in the console.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance.</td>
</tr>
</table>

#### IT-17

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**IT-17: Login screen :left_right_arrow: GameData.login :left_right_arrow: AccountManager**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

Checks that the Login screen sends the trimmed username and the password to `AccountManager.login`. On success, the player's saved difficulty and sound setting are loaded into the UI and the main menu shows that player's statistics. On failure, an error is shown.
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Create "kid" (password `typ!ng#1`). Set the default difficulty to HARDCORE and Sound to OFF, then log out.<br>2. Main menu → LOG IN. Log in with `"  kid "` and a wrong password.<br>3. Log in with the correct password.<br>4. Open STATS &amp; SETTINGS.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>IT-16 passes.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>Step 2: "Incorrect username or password" in red, and the card shakes. Step 3: the player screen shows "PLAYER · KID" and kid's points, best WPM and levels cleared. Step 4: HARDCORE and OFF are selected.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Integration test (black box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Login; settings saved per player</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Manual</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>Wrong password: 'Incorrect username or password'. Logging in with extra spaces around the username worked and showed the player screen. Sound OFF and HARDCORE were chosen; after logging out and in again both were still selected on STATS & SETTINGS.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance.</td>
</tr>
</table>

#### IT-18

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**IT-18: Create-account popup :left_right_arrow: AccountManager and GlobalSettings**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>Checks how the popup works with the back-end rules. Before a parental password exists, anyone can create an account, and ticking "Enable parental controls" sets the parental password. After that, the popup requires the parent password. Back-end errors are shown as messages, not crashes.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. On a fresh `data/`, create "kid1" without parental controls, then "kid2" with "Enable parental controls" ticked and parent password `teach`.<br>2. Open `data/settings.json`.<br>3. CREATE ACCOUNT again: try "kid3" with parent password `wrong`, then with `teach`.<br>4. Try "KID1" (different case) and "a:b".
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>IT-16 passes.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>Step 1: the popup closes and "Account created. Log in to play!" is shown both times. Step 2: settings.json contains the parental password. Step 3: the popup asks for "Parent password (required)"; "Wrong parent password." first, then the account is created. Step 4: "That username is taken or not allowed." both times.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Integration test (black box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Account creation; parental controls</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Manual</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

kid1 was created without the box, kid2 with 'Enable parental controls' and parent password `teach`: 'Account created. Log in to play!' both times, and `data/settings.json` held `"parentalPassword": "teach"`. The next CREATE ACCOUNT showed 'Parent password (required)': `wrong` gave 'Wrong parent password.', then kid3 was created with `teach`.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance. Step 4 (KID1 and a:b) was run before the parent password existed (see VT-03 and VT-24); both were refused with 'That username is taken or not allowed.'.</td>
</tr>
</table>

#### IT-19

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**IT-19: GameScreen :left_right_arrow: GameLoop (rendering and key routing)**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

Checks the connection Main key handler → `GameScreen.onKey` → `GameLoop.handleKey`/`activatePowerUp`, and that `GameScreen` draws the loop's state: each asteroid as a rock with its word, typed letters in yellow, a glow on the target, explosions, shield hits and the HUD values.
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Log in and press START NEW GAME (Easy).<br>2. Type the first letter of a word, then the rest.<br>3. Press a wrong letter.<br>4. Let one asteroid hit the planet.<br>5. Press Esc, then RESUME. Press 0, then 0 again.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>IT-17 passes.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>Step 2: the asteroid closest to the planet starting with that letter is locked (glow), typed letters turn yellow and appear in the input strip, an explosion and the points float up, and "ASTEROIDS 1/10" and SCORE update. Step 3: the input strip shakes and "−5" appears (the score never goes below 0). Step 4: the shield bar loses a segment and "SHIELD 4/5" is shown. Step 5: the PAUSED dialog appears and the game freezes and resumes each time.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Integration test (black box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>FR 3, FR 12, FR 13, FR 23</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Manual</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>HUD 'LEVEL 1 · MOON · NORMAL', 'ASTEROIDS 0/10', 'SCORE 00000', 'SHIELD 5/5'. Typing a first letter locked the asteroid with that word, finished words destroyed it, and ASTEROIDS and SCORE went up. A wrong key at score 0 kept 'SCORE 00000'. Esc and 0 both opened PAUSED and the asteroids did not move until resumed. Shield hits: see VT-06.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance. Glow, letter colours and the input-strip shake are drawn on a canvas, so the driver could not read them; check them by eye on Windows.</td>
</tr>
</table>

#### IT-20

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**IT-20: GameScreen end of level → LevelSaver → menu, level select and statistics**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

Checks that when the loop reports `LEVEL_CLEARED` or `GAME_OVER`, `GameScreen` calls `GameData.recordSession` and `LevelSaver.saveLevelResult`, shows the save message, and that the other screens read the updated data.
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. A new player clears level 1 (the 10 asteroids, then the Moon Titan).<br>2. Watch the top-right corner of the LEVEL COMPLETE dialog.<br>3. Click LEVEL SELECT.<br>4. Go back to the player screen, then open STATS &amp; SETTINGS (SESSION and LIFETIME).<br>5. Open `data/players/<user>/progress.json` and `statistics.json`.<br>6. Lose level 2 on purpose.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>IT-19 passes.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

Step 2: "saving..." changes to "Game successfully saved" after about 1 s, and NEXT LEVEL is shown. Step 3: Moon shows "CLEARED" and Mars "UNLOCKED". Step 4: "Levels cleared 1 of 5", the statistics are not zero and Bosses defeated is 1. Step 5: `currentLevel` is 2, `completedLevels` is \[1\], and the statistics match. Step 6: "SHIELD DOWN" with "Game successfully saved", and level 3 stays locked.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Integration test (black box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>FR 8, FR 76–78, FR 102–108</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Manual</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

Level 1 cleared (titan included): 'Game successfully saved' with NEXT LEVEL and REPLAY. LEVEL SELECT: Moon 'CLEARED', Mars 'UNLOCKED', the rest 'LOCKED'. Player screen: 'Levels cleared 1 of 5', total 248; LIFETIME Bosses defeated 1. `progress.json`: currentLevel 2, completedLevels \[1\], levelHighScores {"1": 248}. Losing level 2: 'SHIELD DOWN', 'Game successfully saved', and Saturn stayed locked.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance.</td>
</tr>
</table>

#### IT-21

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**IT-21: High Scores screen :left_right_arrow: HighScoreBoard (highscores.json)**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

Checks that the High Scores screen reads `GameData.highScores()` and shows the top ten for each level tab, that the logged-in player's rows are highlighted, and that an unreadable file shows an empty board instead of a crash.
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Two players each finish level 1 with different scores.<br>2. Open HIGH SCORES and click the "1 · MOON" tab, then "2 · MARS".<br>3. Log out and open HIGH SCORES from the main menu.<br>4. Close the game. Replace `data/highscores.json` with `{bad json`. Start the game and open HIGH SCORES.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>IT-20 passes.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>Step 2: Moon lists both players, highest first. The current player's row is highlighted and marked "(you)". Mars shows "No scores on Mars yet. Be the first!". Step 3: the board opens without a login. Step 4: the screen opens and shows the "No scores" message.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Integration test (black box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>FR 83, FR 84; NFR 26</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Manual</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass (partial)</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

With 10 scores on level 1 (p01–p10, 100–1000), kid2's 240 went in at 9th place, the row was marked 'kid2 (you)', and p01 (100) dropped off, leaving 10 rows highest first. HIGH SCORES opened from the main menu without a login. With `highscores.json` replaced by `{bad json`: 'No scores on Moon yet. Be the first!', no crash.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

Tester: Lance. The 2 · MARS tab was not opened in this run. Setup: `highscores.json` was filled with 10 example scores (test data).
</td>
</tr>
</table>

#### IT-22

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**IT-22: Parent / Teacher screens :left_right_arrow: AccountManager parent actions**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

Checks that the Parent / Teacher login calls `loginParent`, that the table is filled from `getAllAccounts()` (every account once a parent password exists), and that each button calls the matching back-end method and shows its result or error. Also checks that leaving the screen calls `logoutParent`.
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. From the main menu click PARENT / TEACHER and enter `teach`.<br>2. Check the table columns and rows.<br>3. Click RESET PASSWORD with no row selected.<br>4. Select kid2 → RESET PASSWORD → `n3w!pa$s`.<br>5. Select kid2 → VIEW STATS &amp; PROGRESS, then CLOSE.<br>6. RESET TYPING STATS → YES.<br>7. Select kid1 → SET PLAY TIME LIMIT → 30, WEEKLY; then 0.<br>8. Select kid2 → SET PLAY HOURS → 4 PM to 8 PM.<br>9. RESET HIGH SCORES → YES.<br>10. Press &lt; BACK, then open PARENT / TEACHER again.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

IT-18 passes (parent password `teach`; kid1 without and kid2, kid3 with parental controls).
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>Step 2: columns Username, Progress, Score, Time limit, Play hours; kid1, kid2 and kid3 are all listed. Step 3: "Select a player in the table first." Steps 4–9: the matching confirmation is shown ("Password reset (kid2).", "STATS · KID2" popup, "Statistics reset (kid2).", "30 min weekly", "Time limit removed (kid1).", "Play hours set to 4:00 PM to 8:00 PM (kid2).", "High scores reset."), the table updates and the JSON files change. Step 10: the password is asked for again.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Integration test (black box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Parental controls; play-time limits; play hours; resetting high scores</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Manual</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

Table columns: Username, Progress, Score, Time limit, Play hours; kid1, kid2 and kid3 all listed. No row: 'Select a player in the table first.'. Then 'Password reset (kid2).', the 'STATS · KID2' popup (lifetime stats, current level, levels cleared, difficulty, best scores) closed with CLOSE, 'Statistics reset (kid2).', '30 min weekly' then 'Time limit removed (kid1).', 'Play hours set to 4:00 PM to 8:00 PM (kid2).' and 'High scores reset.'. After \< BACK the password was asked for again. All 40 checks passed.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance.</td>
</tr>
</table>

#### IT-23

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**IT-23: Settings and difficulty toggles :left_right_arrow: Progress (saveSettings)**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

Checks that the Sound ON/OFF toggle and the difficulty toggles (on STATS & SETTINGS and on the level screen) call `GameData.saveSettings()`, which writes `Progress.difficulty` and `settings.soundEnabled`. Also checks the mapping of UI labels to the enum: Easy → NORMAL, Normal → MEDIUM, Hardcore → HARDCORE.
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. On STATS & SETTINGS, choose Sound OFF and NORMAL.<br>2. Open `progress.json`.<br>3. On SELECT LEVEL, choose HARDCORE and start level 1.<br>4. Check the HUD title.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>IT-17 passes.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

Step 2: `"difficulty": "MEDIUM"` and `"soundEnabled": false`. Step 4: the HUD reads "LEVEL 1 · MOON · HARDCORE", and `progress.json` now says `HARDCORE`.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Integration test (black box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Settings; difficulty selection</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Manual</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

NORMAL saved `"difficulty": "MEDIUM"` in `progress.json`. HARDCORE started 'LEVEL 1 · MOON · HARDCORE'. Sound OFF and HARDCORE were still selected after logging out and in.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance.</td>
</tr>
</table>

#### IT-24

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**IT-24: Screens.toGame :left_right_arrow: play-time limit and play hours (AccountManager)**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

Checks that starting a level asks `isOverPlayTimeLimit()` and `isOutsidePlayWindow()` first, and shows "TIME'S UP" or "NOT PLAY TIME" instead of starting the level. The tutorial is not blocked by the time limit.
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. As a parent, set kid3's limit to 1 minute, DAILY.<br>2. Log in as kid3 and play until more than 60 s have been used.<br>3. Press START NEW GAME, then SELECT LEVEL → START LEVEL.<br>4. Open HOW TO PLAY → TRY IT!.<br>5. As a parent, set kid2's play hours to a window that does not include the current time. Log in as kid2 and press START NEW GAME.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>IT-22 passes.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>Step 3: the "TIME'S UP" popup is shown and the level does not start. Step 4: the tutorial still starts. Step 5: "NOT PLAY TIME" with "You can play from 4:00 PM to 8:00 PM. Come back then!", and the level does not start.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Integration test (black box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Play-time limits; play hours</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Manual</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>kid3 at 60 s of a 1-minute daily limit: START NEW GAME and SELECT LEVEL → START LEVEL both showed 'TIME'S UP' ('You have reached your play time limit. Ask a parent or teacher for more time.') and stayed on the menu. HOW TO PLAY → TRY IT! still started the tutorial. kid2 with play hours 4:00 PM–8:00 PM (outside the current time): 'NOT PLAY TIME', 'You can play from 4:00 PM to 8:00 PM. Come back then!'.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

Tester: Lance. Setup: kid3's `playTimeUsedSeconds` was set to 60 in `credentials.json` (test data), because game time runs slower than real time on the virtual display.
</td>
</tr>
</table>

---

## 5. Validation Testing

### Approach

Validation testing asks: does the finished game do what our requirements say? Each case takes one requirement (or a few related ones) and checks it the way a user would, through the screen and without looking at the code. Inputs come from equivalence classes (valid or invalid passwords, locked or unlocked levels, parent or player), boundary values (5 vs 6 password characters, exactly 10 asteroids, 3 charges, a 1-minute limit) and our use cases. When JUnit already checks the rule underneath, the test is listed under Automation, but the manual case still has to pass: only that shows the requirement works in the real game.

**Before every case:** start the game with `mvnw.cmd javafx:run`. Use a clean copy of the example `data/` folder, or move it aside when the case asks for an empty one (the cases that create `kid1` themselves). Words are random, so type whatever is on screen.

---

#### VT-01

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**VT-01: Create an account (password rules)**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>A new player can create an account. The password must have at least 6 characters, at least 1 number and at least 2 symbols. Invalid input is refused with a clear message.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

On the main menu click LOG IN, then CREATE ACCOUNT, and try, one at a time:<br>1. Username blank → CREATE<br>2. `kid1` / `ab1!@` (5 chars)<br>3. `kid1` / `abcd!@` (no number)<br>4. `kid1` / `abcd1!` (1 symbol)<br>5. `kid1` / `ab 1!x` (a space is not a symbol)<br>6. `kid1` / `abc1!@` with confirm `abc1!#`<br>7. `kid1` / `typ!ng#1` with confirm `typ!ng#1`
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

Empty `data/` folder (so no parental password exists yet).
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

1: "Pick a username." 2–5: the password rule text is shown in red. 6: "Passwords don't match." 7: the popup closes, the username box is filled with `kid1`, and "Account created. Log in to play!" is shown.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Validation test (black box: equivalence classes and boundary values)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Account creation; password rules</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Manual (rule also checked by `AccountManagerTest.passwordRulesEnforced`)
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>Blank username: 'Pick a username.'. Each password that breaks the rule showed the rule. Mismatched confirm: 'Passwords don't match.'. A valid password closed the popup, filled in the username and showed 'Account created. Log in to play!'.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

Tester: Lance. The valid password used was `typ!ng#1`.
</td>
</tr>
</table>

#### VT-02

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**VT-02: Log in and log out**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>A registered player can log in with the correct username and password and cannot log in otherwise. The password can be shown or hidden. Logging out returns to the main menu.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Main menu → LOG IN. Enter `kid1` and `wrong!!1`, then press Enter.<br>2. Enter `nobody` and `typ!ng#1`.<br>3. Enter `kid1` and `typ!ng#1`, click SHOW, then HIDE.<br>4. Press Enter.<br>5. On the player screen click LOG OUT (or press Esc).
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

`kid1` exists.
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>1–2: "Incorrect username or password" and the card shakes. 3: SHOW shows the password as text and the button changes to HIDE. HIDE masks it again. 4: the player screen shows "PLAYER · KID1". 5: back to the main menu.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Validation test (black box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Login / logout</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Manual (`AccountManagerTest.loginWrongPasswordFails`, `loginMissingAccountFails`)
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>Wrong password and an unknown user: 'Incorrect username or password' both times. SHOW showed the password and changed to HIDE; HIDE masked it again. Enter opened the player screen. LOG OUT returned to the main menu ('Type fast. Save your planet.').</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance.</td>
</tr>
</table>

#### VT-03

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**VT-03: Usernames must be unique (case-insensitive)**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>Two accounts cannot share a username, including names that differ only in upper or lower case, because Windows folder names ignore case.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. CREATE ACCOUNT `kid1` / `abc1!@`.<br>2. CREATE ACCOUNT `KID1` / `abc1!@`.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

`kid1` exists and no parental password is set.
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

Both attempts show "That username is taken or not allowed." and no new folder appears under `data/players/`.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Validation test (black box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Account creation; NFR 14</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Manual (`AccountManagerTest.createDuplicateUsernameFails`, `JsonDataRepositoryTest.accountExistsIgnoresCase`)
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>KID1 was refused with 'That username is taken or not allowed.' and no new folder was created.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance.</td>
</tr>
</table>

#### VT-04

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**VT-04: Type a word to destroy its asteroid**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>Asteroids fall with a word on them. Typing the first letter locks onto the asteroid with that first letter that is closest to the planet. Each correct letter is highlighted and finishing the word destroys the asteroid. Longer words come on bigger asteroids, harder levels use longer words, and words do not repeat often.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. START NEW GAME (Easy). Wait until two asteroids are on screen.<br>2. Type the first letter of the lower one.<br>3. Type the rest of its word, using CAPS LOCK for half of the letters.<br>4. Watch 20 asteroids on level 1, then compare with the words on level 4 (use an account that has unlocked it).
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

Logged in as `kid1`.
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>2: the lower asteroid glows. The typed letters turn yellow and appear in the input strip. 3: upper-case letters are accepted, the asteroid explodes, and its points float up. 4: level 1 words are short (3–5 letters, small asteroids), level 4 words are clearly longer and drawn on bigger asteroids, and no word repeats within about 20 asteroids.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Validation test (black box: use-case scenario)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>FR 3; word bank (word tiers, no repeats)</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Manual (`GameLoopTest.firstLetterLocksTarget`, `typingWordDestroysAsteroid`, `upperCaseCounts`; `WordBankTest.noRepeatWithinTwentyOneWords`)
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>Typing the first letter locked that asteroid and finishing the word destroyed it; each one was counted. Level 1 words had 3–4 letters (for example sock, hair, vote, blow, vine, rope, fuel).</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

Tester: Lance. Upper-case typing and repeats within 20 words were not tried here (covered by `GameLoopTest` and `WordBankTest`). Visual effects are drawn on a canvas and were not read by the driver.
</td>
</tr>
</table>

#### VT-05

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**VT-05: Scoring and wrong-key penalty**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>An asteroid's size comes from its word: up to 5 letters is small (10 points), 6 to 8 is medium (50) and 9 or more is big (100). Points are multiplied by the difficulty: Easy 0.75×, Normal 1×, Hardcore 1.5×. Every wrong key costs 5 points, but the score never goes below 0.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Start level 1 on Normal and press a wrong letter before any points are scored.<br>2. Destroy several asteroids and note SCORE after each (level 1 words are small).<br>3. Press 2 wrong letters.<br>4. Repeat step 2 on Easy and on Hardcore.<br>5. On a later level, destroy a medium (6–8 letters) and a big (9+ letters) asteroid on Normal.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>Logged in.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>1: "−5" appears and SCORE stays 00000. 2: +10 per small asteroid. 3: SCORE goes down by 10. 4: +8 on Easy, +15 on Hardcore. 5: +50 and +100.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Validation test (black box: boundary at 0)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>FR 12; FR 80–82; difficulty selection</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Manual (`ScoreTest.destroyingAsteroidsAwardsPoints`, `incorrectKeystrokeDeductsPoints`, `scoreDoesNotGoNegative`)
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>Wrong key at score 0: SCORE stayed 00000. Normal: 4 small asteroids 0 → 10 → 20 → 30 → 40 (+10 each); 2 wrong keys 40 → 30. Easy: +8 per small asteroid. Hardcore: 0 → 15 → 30 → 45 (+15 each).</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

Tester: Lance. Step 5 was not measured one asteroid at a time; level 5 on Normal reached the titan with exactly 3000 points for 30 asteroids (100 each), which fits big asteroids. Medium and big points are covered by `ScoreTest` and `AsteroidScoringTest`.
</td>
</tr>
</table>

#### VT-06

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**VT-06: Planet shield, status bar and game over**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>Each asteroid that reaches the planet removes one shield bar. The status bar shows the bars and changes colour from green to yellow to red. When the shield reaches 0 the level is lost.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Start level 2 and do not type.<br>2. Watch the status bar after each hit.<br>3. Wait for the fifth hit.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>Logged in. Level 2 unlocked (so the result does not change level 1).</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>2: "SHIELD 5/5" → 4/5 → … with one fewer white segment each time, and the status bar colour changes. 3: the "SHIELD DOWN" dialog shows the summary and "Asteroids destroyed: 0/15", with RETRY, LEVEL SELECT and MAIN MENU, and "Game successfully saved".</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Validation test (black box: boundary shield 1 → 0)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>FR 3; FR 13</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Manual (`PlanetTest`, `GameLoopTest.gameOverWhenShieldGone`)
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>No typing on level 2: shield 5/5 → 4/5 → … → 0, one segment less each time. 'SHIELD DOWN' with 'Asteroids destroyed: 0/15', RETRY, and 'Game successfully saved'.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance. Run on level 2 because level 1 was already cleared, so the dialog said 0/15.</td>
</tr>
</table>

#### VT-07

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**VT-07: Clear a level and unlock the next one**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>A level is cleared by destroying its goal number of asteroids (10, 15, 20, 25, 30 for levels 1–5) and then beating that planet's titan. Clearing a level unlocks the next one.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Start level 1 and destroy asteroids. Watch "ASTEROIDS n/10".<br>2. At 10/10 check that the titan fight starts instead of the level ending.<br>3. Beat the titan.<br>4. Click NEXT LEVEL.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>A new player.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>2: "MOON TITAN ATTACKS!" and the HUD changes to "BOSS HP". 3: the "LEVEL COMPLETE" dialog appears with a summary, NEXT LEVEL, REPLAY and LEVEL SELECT. 4: "LEVEL 2 · MARS" starts with "ASTEROIDS 0/15".</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Validation test (black box: boundary 9 / 10)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>FR 8; FR 119</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Manual (`GameLoopTest.levelClearedAfterRequiredAsteroids`, `LevelSaverTest.clearingLevelUnlocksNextAndSaves`)
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>At 10/10 the level did not end: 'MOON TITAN ATTACKS!' and the HUD changed to 'BOSS HP 75/75'. Beating the titan: 'LEVEL COMPLETE' (Score 248, Asteroids 31, WPM 48, Accuracy 100%) with NEXT LEVEL and REPLAY. Level 2 started with 'ASTEROIDS 0/15'.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance.</td>
</tr>
</table>

#### VT-08

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**VT-08: Level select (locked levels, level info)**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>The level select screen shows all 5 planets. Locked planets are greyed out and cannot be chosen. The info panel shows the goal, the titan, the typing speed the level and its titan expect on each difficulty, and the player's best score.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. As a player who has cleared only level 1, open SELECT LEVEL.<br>2. Click Saturn (level 3).<br>3. Click Mars (level 2).<br>4. Click Moon.<br>5. Click START LEVEL.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>Level 1 cleared.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>1: Moon "CLEARED", Mars "UNLOCKED", Saturn, Neptune and Titan "LOCKED". 2: the planet shakes and the selection does not change. 3: "Level 2 · Mars", "Goal: destroy 15 asteroids", "Boss: Mars Titan (after the goal)", the WPM line (Easy 9 → 21, Normal 19 → 31, Hardcore 29 → 41) and "Your best: 0". 4: "Your best:" shows the level-1 score. 5: level 1 starts.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Validation test (black box: equivalence classes cleared / unlocked / locked)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Level selection; FR 8</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Manual</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>Moon 'CLEARED', Mars 'UNLOCKED', Saturn, Neptune and Titan 'LOCKED'. Clicking SATURN kept Level 1 selected. Mars: 'Goal: destroy 15 asteroids', 'Boss: Mars Titan (after the goal)', 'WPM, level → titan: Easy 9 → 21 · Normal 19 → 31 · Hardcore 29 → 41', 'Your best: 0'. Moon: 'Your best: 248'.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance.</td>
</tr>
</table>

#### VT-09

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**VT-09: Difficulty (crowding, power-ups, titan health) and speed-up**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>Difficulty no longer changes fall speed. Instead, harder settings keep more asteroids on screen (Easy no minimum, Normal at least 2, Hardcore at least 3 and one more allowed), make power-ups rarer (10%, 6%, 4%), turn off the free Mega Blast on Hardcore, give more points, and give each titan more health. Within a level, asteroids get faster as more are destroyed (2% each, up to 20%).</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Start level 1 on Easy, then on Hardcore, and count the asteroids on screen in the first seconds.<br>2. Start level 5 on Easy, Normal and Hardcore and read the titan's HP when the fight starts.<br>3. On Easy, destroy 9 asteroids and compare a new asteroid's fall with the first one.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>Logged in.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>1: Easy starts with one asteroid; Hardcore starts with 3 at once. 2: Titan King HP 117, 200 and 283. 3: new asteroids fall noticeably faster (about 18%). The HUD shows the chosen difficulty.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Validation test (black box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Difficulty selection; FR 4</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Manual (`LevelTest.difficultyMultipliersAreCorrect`, `GameLoopTest.speedUsesDifficulty`, `levelSpeedsUpAsAsteroidsAreDestroyed`)
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass (partial)</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>Titan King HP: Easy 117, Normal 200, Hardcore 283; Mars Titan on Normal 129. The HUD showed the chosen difficulty each time.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

Tester: Lance. Asteroid counts in the first seconds and the speed-up were not measured: on the virtual display game time runs slower than real time, so timings mean little. Covered by `GameLoopTest` and `LevelTest`; check steps 1 and 3 by eye on Windows.
</td>
</tr>
</table>

#### VT-10

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**VT-10: Earn power-ups (maximum 3 of each), free Mega Blast**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>Coloured asteroids give one charge of their power-up when destroyed, up to 3 of each. Every level gets at least one power-up by halfway through. On Easy and Normal, a free Mega Blast is given when the screen is nearly full and the player has none. All three power-ups can be used on every level.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Play level 1 until a coloured asteroid appears, then type it.<br>2. Collect 4 of the same kind.<br>3. On level 1 (Easy) stop typing and let asteroids pile up.<br>4. Press 2, then 2 again before typing a word.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>Logged in.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

1: the HUD count goes up, for example "\[1\] SLOW TIME x1". 2: the count stops at x3. 3: "FREE MEGA BLAST! PRESS 3" and "\[3\] MEGA BLAST x1". 4: "GRAPESHOT ARMED: TYPE A WORD!", the icon shows ARMED; the second press shows "GRAPESHOT IS ALREADY ARMED" and no charge is spent.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Validation test (black box: boundary 3 / 4 charges)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>FR 10; FR 14</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Manual (`PowerUpInventoryTest.collectStopsAtMax`, `GameLoopTest.grapeshotRefusedOnNormalLevel`, `slowTimeRefusedOnBossLevel`)
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass (partial)</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

Typing coloured asteroids added charges (for example '\[1\] SLOW TIME x1', '\[2\] GRAPESHOT x1'). With no typing on level 1 Easy: 'FREE MEGA BLAST! PRESS 3' and '\[3\] MEGA BLAST x1'. Key 2: 'GRAPESHOT ARMED: TYPE A WORD!'; a second press: 'GRAPESHOT IS ALREADY ARMED' and the charge count did not change.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

Tester: Lance. Step 2 (the maximum of 3) was not reached because power-up asteroids are random; covered by `PowerUpInventoryTest`.
</td>
</tr>
</table>

#### VT-11

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**VT-11: Using Slow Time, Grapeshot and Mega Blast**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>Slow Time (key 1) slows falling asteroids to 40% speed for 5 seconds. Grapeshot (key 2) arms a blast: the next word typed also destroys every asteroid within 150 px of it. Mega Blast (key 3) destroys every falling asteroid and scores them. In a titan fight, asteroids already flying at the titan are not slowed or destroyed.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. With a Slow Time charge and asteroids on screen, press 1 and watch the timer under the icon.<br>2. Press 1 again while it is active.<br>3. With a Grapeshot charge, press 2 and type a word that has other asteroids near it.<br>4. With a Mega Blast charge and several asteroids on screen, press 3.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>VT-10 has given the charges.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>1: "SLOW TIME!", the timer counts 5s → 0s, asteroids slow down, then return to normal speed. 2: nothing is used. 3: the typed asteroid and those near it explode. 4: "MEGA BLAST!", every falling asteroid explodes, and SCORE and ASTEROIDS increase.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Validation test (black box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>FR 9</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Manual (`GameLoopTest.slowTimeSlowsAsteroids`, `slowTimeWearsOff`, `megaBlastClearsScreen`)
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass (partial)</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>Mega Blast with 2 asteroids on screen destroyed both (ASTEROIDS 0 → 2, SCORE went up). Slow Time used its charge (1 → 0) and the timer under the icon counted down ('4s').</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

Tester: Lance. When Slow Time was pressed there were no asteroids on screen, so the slow-down was not measured, and the Grapeshot blast on nearby asteroids was not observed. Both are covered by `GameLoopTest`. Repeat steps 1 and 3 on Windows.
</td>
</tr>
</table>

#### VT-12

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**VT-12: Titan fights (every level)**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>Every level from 1 to 5 ends with its own titan (Moon Titan, Mars Titan, Saturn Titan, Neptune Titan, Titan King). Reaching the asteroid goal starts the fight. Typed asteroids fly into the titan and take 1 HP per letter. The titan attacks every 10 s for 1 shield bar. Its health depends on the level and difficulty (it is the letters a player at the target WPM types in 50 s). Beating the Titan King clears the game.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Start level 1 on Easy and destroy 10 asteroids.<br>2. Type more asteroids and watch the HP.<br>3. Stop typing and watch "attacks in Ns" reach 0.<br>4. Defeat the titan.<br>5. Read the titan HP on level 2 Normal and on level 5 Easy, Normal and Hardcore.<br>6. Defeat the Titan King on level 5.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>Logged in. Level 5 unlocked for steps 5–6 (test account).</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>1: banner "MOON TITAN ATTACKS!", the HUD shows "BOSS HP 75/75" and the titan is drawn with its name, HP and timer. 2: HP drops. 3: the shield loses 1 bar. 4: "LEVEL COMPLETE". 5: Mars Titan 129; Titan King 117, 200 and 283. 6: "You beat the Titan King and cleared every planet!". If the shield reaches 0 in a fight, "SHIELD DOWN" says how much HP the titan had left.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Validation test (black box: use-case scenario)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>FR 14; FR 119–125</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Manual (`BossTest`, `GameLoopTest` boss tests)
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass (partial)</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>Level 1 Easy: 'MOON TITAN ATTACKS!', 'BOSS HP 75/75', 'MOON TITAN 0/75' and 'attacks in 10s'; typed asteroids brought it to 0 and 'LEVEL COMPLETE'. Mars Titan on Normal: 129/129. Titan King: Easy 117, Normal 200, Hardcore 283. Losing in the fight: 'SHIELD DOWN' with 'The Titan King had 117 HP left.' and the game saved. Titan King beaten on Easy: 'LEVEL COMPLETE' (Score 3225, Asteroids 43, Accuracy 100%), 'You beat the Titan King and cleared every planet!', 'Game successfully saved', and all 5 planets 'CLEARED'.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

Tester: Lance. Step 3 could not be seen on its own: with no typing, asteroids emptied the shield (5 → 0) in under 15 s, before the titan's first attack. The 10 s attack is covered by `GameLoopTest`. A player who stops typing in a titan fight loses very fast; check if that is intended.
</td>
</tr>
</table>

#### VT-13

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**VT-13: Pause, resume, restart and quit**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

During play the game can be paused with Esc, `0` or the PAUSE button. While paused, nothing moves and typing is ignored. The pause menu can resume, restart the level, or quit (after a confirmation).
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. During level 1 press Esc, wait 10 s, and type some letters.<br>2. Press Esc again.<br>3. Press 0, then 0.<br>4. Click PAUSE → RESTART LEVEL.<br>5. PAUSE → QUIT TO MENU → NO, then QUIT TO MENU → YES.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>Logged in.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>1: the "PAUSED" dialog appears, asteroids do not move, and typed keys do nothing. 2 and 3: the game resumes from the same positions. 4: the level starts again with score 0 and a full shield. 5: NO returns to the pause menu. YES ("Leave this level? Progress in this level is lost.") goes to the main menu.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Validation test (black box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>FR 23</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Manual (`GameLoopTest.pauseStopsTheLoop`, `zeroKeyTogglesPause`, `restartResetsEverything`)
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>Esc and 0 both opened 'PAUSED' and the asteroids stopped; resuming started them again. RESTART reset SCORE, ASTEROIDS and SHIELD. QUIT TO MENU → NO went back to PAUSED, YES left the level.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance.</td>
</tr>
</table>

#### VT-14

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**VT-14: How to Play and the tutorial level**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>HOW TO PLAY explains the game in 6 animated steps. TRY IT! starts a practice level where the shield cannot break, the word is always "asteroid", and nothing is saved to the player's records. The practice level needs a logged-in player.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Before logging in, open HOW TO PLAY from the main menu and click TRY IT!.<br>2. Log in, open HOW TO PLAY and go through the steps with NEXT &gt; and &lt; PREV.<br>3. Click TRY IT!.<br>4. Let several asteroids hit the planet.<br>5. Destroy 5 asteroids.<br>6. Check LIFETIME statistics and HIGH SCORES.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

\<code\>kid1\</code\> exists.
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>1: "PLEASE LOGIN FIRST!" with "Log in to your account to try the tutorial."; Enter closes it. 2: "Step 1 of 6" to "Step 6 of 6"; PREV and NEXT stop at the ends. 3: "TUTORIAL · YOUR SHIELD CAN'T BREAK HERE" and every word is "asteroid". 4: the shield stays 5/5. 5: "TUTORIAL COMPLETE" with START LEVEL 1, and no save message. 6: lifetime statistics and high scores have not changed.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Validation test (black box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>FR 51; tutorial / help</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Manual (`GameLoopTest.tutorialUsesTutorialWord`, `tutorialPlanetTakesNoDamage`, `LevelSaverTest.tutorialSavesNothing`)
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>Without a login TRY IT! showed 'PLEASE LOGIN FIRST!' / 'Log in to your account to try the tutorial.', and Enter closed it. Logged in: 'Step 1 of 6' to 'Step 6 of 6'; NEXT stopped at 6 and PREV went back to 5. TRY IT!: 'TUTORIAL · YOUR SHIELD CAN'T BREAK HERE', 'ASTEROIDS 0/5', every word 'asteroid'. After 25 s with no typing the shield was still 5/5. 5 asteroids: 'TUTORIAL COMPLETE' (Score 190) with START LEVEL 1, REPLAY and LEVEL SELECT, and no save message. LIFETIME did not count the tutorial.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance.</td>
</tr>
</table>

#### VT-15

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**VT-15: Autosave after each level**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>When a level ends (won or lost), the game saves the player's progress, statistics and high score automatically. It shows "saving..." and then "Game successfully saved", or an error message instead of crashing.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Clear level 1 (including its titan) and watch the top-right corner of the dialog.<br>2. Close the window with the X button without going back to the menu.<br>3. Start the game again and log in.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>A new player.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>1: "saving..." then "Game successfully saved" (about 1 s). 3: the menu shows "Levels cleared 1 of 5", and level 2 is unlocked.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Validation test (black box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>FR 76–78; NFR 26</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Manual (`LevelSaverTest`)
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass (partial)</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

Every level end showed 'Game successfully saved'. The same `data/` folder was used by more than 8 separate runs of the game, and each time kid1's progress (levels cleared, best scores, unlocked levels) and statistics loaded correctly.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance. The window was closed by ending the process, not with the X button: the virtual display has no window manager. Test the X button on Windows (ST-05).</td>
</tr>
</table>

#### VT-16

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**VT-16: High score table**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>Each level has a top-ten table. A score is added when it beats that player's best score on the table. Entries are sorted highest first, and the current player is highlighted. The table can be opened from the main menu without logging in.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. `kid1` finishes level 1, then again with a lower score.<br>2. Open HIGH SCORES → 1 · MOON.<br>3. Have 11 different results reach the board (several accounts, or edit `highscores.json` to hold 10 entries first).
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>Logged in.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>2: kid1 appears once with the higher score (the lower one is not added), highest first, highlighted and marked "(you)". 3: only 10 rows are shown, and the lowest score is dropped.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Validation test (black box: boundary 10 / 11 entries)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>FR 83; FR 84</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Manual (`HighScoreBoardTest.keepsOnlyTopTen`, `LevelSaverTest.onlyPersonalBestsGoOnHighScoreTable`)
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass (partial)</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>With 10 scores on level 1 (100–1000), kid2's 240 went in at 9th place, marked 'kid2 (you)', and the 100 entry dropped off, leaving 10 rows sorted highest first.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

Tester: Lance. Step 1 (a lower second score is not added) was not repeated in the GUI; covered by `HighScoreBoardTest` and `LevelSaverTest`. Setup: `highscores.json` was filled with 10 example scores (test data).
</td>
</tr>
</table>

#### VT-17

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**VT-17: Typing statistics (session and lifetime)**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>The STATS & SETTINGS screen shows Total points, Best WPM, Average WPM, Accuracy, Errors, Words typed, Time played, Bosses defeated and Boosters used. SESSION covers this login only, and LIFETIME covers every login.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Log in and open STATS &amp; SETTINGS. Note the SESSION and LIFETIME values.<br>2. Play the tutorial, then level 1 with 2 deliberate wrong keys.<br>3. Open STATS &amp; SETTINGS again.<br>4. Log out, log in, and open it again.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>A player with at least one earlier game.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>1: SESSION is all zero, and Accuracy shows "-". 3: SESSION shows the errors, words typed and a WPM close to the end-of-level summary, and LIFETIME increased by the same amounts. Total points mean the same thing on both tabs. 4: SESSION is back to zero, and LIFETIME keeps the totals.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Validation test (black box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>FR 102–108</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Manual (`StatisticsTest`, `LevelSaverTest.statisticsAreUpdated`)
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Fail</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>Step 1: SESSION all 0 and Accuracy '-' (correct). After the tutorial and level 1 with 2 wrong keys (Score 248, Accuracy 99%): SESSION showed Total points 438, Errors 2, Words typed 36; LIFETIME showed Total points 248 and Words typed 92 (61 before, so +31: the tutorial was not counted).</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance. 'Total points' means different things on the two tabs. SESSION adds every score of this login, tutorial included (190 + 248 = 438). LIFETIME adds only the best score of each level (248). So SESSION can be higher than LIFETIME, which looks wrong to a player. Words typed also counts tutorial words on SESSION but not on LIFETIME.</td>
</tr>
</table>

#### VT-18

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**VT-18: Parent / teacher password and access**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>The first time PARENT / TEACHER is opened, the user chooses a password (4 or more characters, typed twice). After that, the password is needed to enter. Leaving the parent screen locks it again.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. On a fresh `data/`, open PARENT / TEACHER from the main menu. Enter `abc` / `abc`.<br>2. Enter `teach` / `teech`.<br>3. Enter `teach` / `teach`.<br>4. Click &lt; BACK, then PARENT / TEACHER again. Enter `wrong`.<br>5. Enter `teach`.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>No parental password set. (In this build the parent password can also be set by ticking "Enable parental controls" when creating an account; see IT-18.)</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

1: "Use 4 or more characters." 2: "Passwords don't match." 3: the PARENT / TEACHER controls open. 4: only one password box is shown. `wrong` gives "Wrong password. Try again.", and the box shakes and clears. 5: the controls open.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Validation test (black box: boundary 3 / 4 characters)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Parental controls</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Manual (`GlobalSettingsTest`, `AccountManagerTest.parentalPasswordOnlyChangedByParent`)
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass (partial)</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

On a folder with no parent password: 'No parent password yet. Choose one to set it up.'. With the password set: 'Enter the parent password to continue.'; a wrong one gave 'Wrong password. Try again.' and `teach` opened the controls. After \< BACK the password was asked for again. `data/settings.json` held the password.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

Tester: Lance. In this run the password was set through the create-account popup (IT-18), so the 'Use 4 or more characters.' and 'Passwords don't match.' messages of steps 1–2 were not shown on this build. By design (`AccountManager.login`) the parent password also logs into any player account; check that this is in the requirements.
</td>
</tr>
</table>

#### VT-19

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**VT-19: Parent manages players (view stats, reset password, statistics, high scores)**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>In parent mode the parent sees every account on the computer and can view a player's statistics and progress, reset their password (password rules still apply), reset their typing statistics (this also clears their best scores, but keeps level progress), and reset the global high scores.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Open PARENT / TEACHER and check the table.<br>2. Select kid2 → VIEW STATS &amp; PROGRESS → CLOSE.<br>3. Select kid2 → RESET PASSWORD → `weak`, then `n3w!pa$s`.<br>4. RESET TYPING STATS → YES.<br>5. RESET HIGH SCORES → YES.<br>6. Log in as kid2 with the old password, then with the new one.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

Parental password `teach` set. kid1 (no parental box), kid2 and kid3 (parental box) exist.
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>1: kid1, kid2 and kid3 are listed. 2: "STATS · KID2" with Lifetime typing stats, Current level, Levels cleared, Difficulty and Best scores; CLOSE returns to the table. 3: "That password doesn't follow the rule.", then "Password reset (kid2)." 4: "Statistics reset (kid2)." 5: "High scores reset." 6: the old password fails, the new one works, and kid2's LIFETIME statistics are zero.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Validation test (black box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Parental controls (3.1.12); resetting high scores</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Manual (`AccountManagerTest.parentCanResetPassword`, `parentSeesOnlyControlledAccounts`, `parentCanResetGlobalHighScores`)
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

kid1, kid2 and kid3 were listed. 'STATS · KID2' showed lifetime stats, current level, levels cleared, difficulty and best scores; CLOSE went back. `weak`: 'That password doesn't follow the rule.'; then 'Password reset (kid2).'. 'Statistics reset (kid2).'. 'High scores reset.', and HIGH SCORES then showed 'No scores on Moon yet. Be the first!'. kid2's old password gave 'Incorrect username or password' and the new one opened 'PLAYER · KID2'.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance.</td>
</tr>
</table>

#### VT-20

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**VT-20: Daily and weekly play-time limits**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>A parent can set a daily or weekly limit in minutes for a controlled account, or remove it with 0. When the limit is reached, the player cannot start a level. The count starts over the next day (daily) or after 7 days (weekly).</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. SET PLAY TIME LIMIT for kid3: enter `abc`, then `-5`.<br>2. Enter `1`, DAILY → SAVE.<br>3. Log in as kid3 and play until more than 60 s have been played in total.<br>4. Press START NEW GAME.<br>5. Change the PC date to tomorrow and try again.<br>6. As a parent, set the limit to `0`.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>Parental password set.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>1: "Type a whole number of minutes." both times. 2: "Time limit set (kid3)." and the table shows "1 min daily". 4: "TIME'S UP" popup, and the level does not start. 5: the level starts. 6: "Time limit removed (kid3)." and the table shows "none".</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Validation test (black box: boundary values)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Play-time limits</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Manual (`CredentialsTest.dailyPlayTimeStartsOverNextDay`, `weeklyPlayTimeLastsSevenDays`, `AccountManagerTest.dailyPlayTimeLimit`)
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass (partial)</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

`abc` and `-5`: 'Type a whole number of minutes.'. 1 minute DAILY: 'Time limit set (kid3).', table '1 min daily'. Limit reached: 'TIME'S UP' and the level did not start. 0: 'Time limit removed (kid3).', table 'none', and START NEW GAME worked again. kid1 30 minutes WEEKLY: table '30 min weekly'.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

Tester: Lance. Setup: kid3's time used was set to 60 s in `credentials.json` (test data). Step 5 (changing the PC date) was not run; the daily and weekly reset is covered by `CredentialsTest`.
</td>
</tr>
</table>

#### VT-21

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**VT-21: Settings: sound and default difficulty**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>The player can turn sound on or off and choose a default difficulty. Both are saved to their account and loaded at the next login. With sound ON, game events make sounds. With sound OFF, they do not.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. On STATS & SETTINGS choose Sound ON and play level 1, listening for sounds on typing, explosions and hits.<br>2. Choose Sound OFF and repeat.<br>3. Choose HARDCORE, log out, and log in again.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>Logged in. Speakers on.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>1: sound effects play. 2: no sound plays. 3: HARDCORE and OFF are still selected, and START NEW GAME uses Hardcore.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Validation test (black box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Settings (sound, difficulty)</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Manual</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Fail</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

The Sound ON/OFF choice is saved and loaded again correctly (IT-17, IT-23). The game has no sound at all: the newest code still contains no audio playback (no `AudioClip` or `MediaPlayer`) and no sound files, so Sound ON has no effect.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance. Add sound effects, or remove the sound setting and requirement. The test machine has no audio device; this result comes from the code as well as the run.</td>
</tr>
</table>

#### VT-22

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**VT-22: Keyboard-only use**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>Every screen can be used without a mouse. Tab moves the focus, which is shown with a glow. Enter activates the focused button. Esc goes back, closes a popup, or pauses. F11 toggles full screen. Each screen's footer lists its keys.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

Without touching the mouse:<br>1. On the main menu press Enter (LOG IN is focused), log in with Tab and Enter.<br>2. Open a menu item with Tab and Enter, and leave it with Esc.<br>3. Press Esc on the player screen.<br>4. Start a level, pause with Esc, resume with Esc.<br>5. Open the Exit dialog and close it with Esc.<br>6. Press F11 twice.<br>7. On SELECT LEVEL press 1–5 to pick a planet.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

`kid1` exists.
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>Every step works from the keyboard. The focused control is visible. 3: logs out to the main menu. 6: F11 enters and leaves full screen. 7: the number key picks that planet (a locked one shakes).</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Validation test (black box, usability)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Usability: keyboard navigation</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Manual</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass (partial)</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>Enter on the main menu opened LOG IN; login worked with Tab and Enter. On the player screen Tab + Enter opened SELECT LEVEL and Esc went back. Esc on the player screen logged out to the main menu, and Esc on the login screen went back to the main menu. On the main menu Tab ×4 + Enter opened 'ARE YOU SURE? / Exit Meteor Strike?' with YES and NO, and Esc closed it. Pause and resume with Esc worked (VT-13).</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

Tester: Lance. F11 could not be confirmed: the virtual display has no window manager, and the window size did not change (`Main` does call `setFullScreen`). Planet keys 1–5 on SELECT LEVEL and the focus glow were not tried. Do these on Windows.
</td>
</tr>
</table>

#### VT-23

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**VT-23: Corrupt save files do not crash the game**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>If a save file is damaged, the game keeps running and uses defaults.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

With the game closed, replace:<br>1. `data/players/kid1/progress.json` with `{{{`<br>2. `data/players/kid1/statistics.json` with `xyz`<br>3. `data/settings.json` with `[`<br>4. `data/players/kid3/credentials.json` with `{{{`<br>5. `data/highscores.json` with `{bad json`<br>Then start the game: open HIGH SCORES and PARENT / TEACHER from the main menu, log in as kid3, then as kid1 and open SELECT LEVEL and STATS &amp; SETTINGS.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

kid1 has saved data. Make a backup copy of `data/` first.
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>HIGH SCORES shows "No scores on Moon yet. Be the first!". PARENT / TEACHER asks to choose a new parent password. kid3: "Incorrect username or password". kid1 logs in with progress back at level 1 and statistics at zero. No crash or stack trace in any step.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Validation test (black box: invalid input)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>NFR 26</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Manual (`JsonDataRepositoryTest.corruptAccountFileReturnsNull`, `corruptHighScoresFileGivesEmptyBoard`)
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>HIGH SCORES: 'No scores on Moon yet. Be the first!'. PARENT / TEACHER: 'No parent password yet. Choose one to set it up.'. kid3: 'Incorrect username or password'. kid1 logged in with 'Levels cleared 0 of 5', only Moon unlocked, and all statistics 0. No crash in any step.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance. The player is not told that a file was damaged; their data is reset without warning.</td>
</tr>
</table>

#### VT-24

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**VT-24: Usernames that are not allowed**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>Usernames that Windows cannot use as folder names, or that could point outside the data folder, are refused.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

CREATE ACCOUNT with a valid password and each of these usernames: `a/b`, `a\b`, `a:b`, `a*b`, `a?b`, `a"b`, `a<b`, `a>b`, `a|b`, `..`, `   `(spaces only).
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>No parental password set.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

Spaces only: "Pick a username." Every other case: "That username is taken or not allowed." No folder or file is created outside `data/players/`.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Validation test (black box: invalid equivalence class)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>NFR 14</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Manual (`JsonDataRepositoryTest.unsafeUsernameRejected`, `windowsInvalidCharactersRejected`)
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

All 10 names (`a/b`, `a\b`, `a:b`, `a*b`, `a?b`, `a"b`, `a<b`, `a>b`, `a|b`, `..`) were refused with 'That username is taken or not allowed.'. Spaces only: 'Pick a username.'. No folder was created for any of them.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance.</td>
</tr>
</table>

#### VT-25

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**VT-25: Main menu and credits (first screen)**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>The first screen, before anyone logs in, is the main menu. It shows the game's name, the credits (developers, team number, term, and that the game was created for CS2212 at Western University) and lets the user log in, see high scores, read How to Play, open parental controls or exit.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Start the game.<br>2. Read the CREDITS card.<br>3. Open HIGH SCORES, HOW TO PLAY and PARENT / TEACHER, and go back with Esc each time.<br>4. Click LOG IN, then &lt; MAIN MENU.<br>5. Click EXIT → NO.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>None.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>1: the main menu is shown first, with LOG IN focused. 2: "Team 1 · Fall 2026", "Developed by Ettore Woods, Mayar Al Jawhary, Rayan Ghazal, Sahaib Rakhra and Lance Zou", "Created as part of CS2212 at Western University". 3: each screen opens without a login, and Esc returns to the main menu. 4: the LOG IN card, then back to the main menu. 5: "Exit Meteor Strike?", NO keeps the menu.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Validation (black box, use-case scenario)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>3.1.3 Main menu</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Partly: `CreditsTest` (6 tests) checks the credit text; the screen itself is manual.
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>The main menu was the first screen. The CREDITS card read 'Team 1 · Fall 2026', 'Developed by Ettore Woods, Mayar Al Jawhary, Rayan Ghazal, Sahaib Rakhra and Lance Zou' and 'Created as part of CS2212 at Western University'. HIGH SCORES, HOW TO PLAY and PARENT / TEACHER opened without a login. LOG IN opened the login card and Esc returned to the main menu. EXIT showed 'ARE YOU SURE?' / 'Exit Meteor Strike?' with YES and NO.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance. The Exit dialog was closed with Esc rather than NO. The player screen footer says 'Group 1 · Fall 2026' while the main menu says 'Team 1'; the team may want one wording.</td>
</tr>
</table>

#### VT-26

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**VT-26: Allowed play hours**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>A parent can choose the hours of the day a player may play, by the computer's clock, or allow any time. Outside those hours the player cannot start a level. A window whose end is earlier than its start crosses midnight.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Parent: select kid2 → SET PLAY HOURS. Enter From `abc`, To `8 PM` → SAVE.<br>2. From `13 PM` → SAVE.<br>3. From `8 PM`, To `8 PM` → SAVE.<br>4. From `4 PM`, To `8 PM` → SAVE (outside the current time).<br>5. Log in as kid2 and press START NEW GAME, then SELECT LEVEL → START LEVEL.<br>6. Parent: set From `20:00` To `7am` (a window that includes the current time). kid2 presses START NEW GAME.<br>7. Parent: ALLOW ANY TIME.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>Parental password set; kid2 exists. Note the computer's current time and choose windows to match.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>1: an error naming the bad time (""abc" is not a time. Try 4 PM or 16:00."). 2: "Hours go from 1 to 12 with AM or PM." 3: "Start and end times must be different." 4: "Play hours set to 4:00 PM to 8:00 PM (kid2)." and the table shows it. 5: "NOT PLAY TIME" with "You can play from 4:00 PM to 8:00 PM. Come back then!" both times. 6: "Play hours set to 8:00 PM to 7:00 AM (kid2)." and the level starts. 7: "Play hours removed (kid2)." and the table shows "any time".</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Validation (black box, equivalence classes, boundary values)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Parental controls: allowed play hours</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Partly: `PlayWindowTest` (IT-14); the screens are manual.
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

`abc`: '"abc" is not a time. Try 4 PM or 16:00.'. `13 PM`: 'Hours go from 1 to 12 with AM or PM.'. Same start and end: 'Start and end times must be different.'. 4 PM–8 PM: 'Play hours set to 4:00 PM to 8:00 PM (kid2).' and the table showed '4:00 PM to 8:00 PM'. kid2 got 'NOT PLAY TIME' / 'You can play from 4:00 PM to 8:00 PM. Come back then!'. 8 PM–7 AM: 'Play hours set to 8:00 PM to 7:00 AM (kid2).' and the level started. ALLOW ANY TIME: 'Play hours removed (kid2).' and the table showed 'any time'.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance. The test machine's clock read about 3:50 AM during the run, so 4 PM–8 PM was outside the window and 8 PM–7 AM inside it.</td>
</tr>
</table>

#### VT-27

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**VT-27: Asteroid size follows word length**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>Longer words come on bigger asteroids that are worth more: up to 5 letters is small, 6 to 8 is medium, and 9 or more is big. The How to Play text explains this.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. On level 1 note the words and their asteroid sizes.<br>2. On level 4 or 5 note the words and sizes.<br>3. Read How to Play step 3 (scoring).
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>Logged in; level 4 or 5 unlocked.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>1: level 1 words have 3–5 letters and are drawn as small rocks worth 10 × multiplier. 2: 6–8 letter words are medium and 9+ letter words are big, worth 50 and 100 × multiplier. 3: the text gives the same rule and the 0.75× / 1.5× multipliers.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Validation (black box, boundary values)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>FR 80–82; word bank tiers</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>

Partly: `AsteroidScoringTest.sizeComesFromWordLength`, `gameLoopUsesDifficultyAndWordLength`.
</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass (partial)</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>Level 1: every word had 3–4 letters and each asteroid was SMALL, worth 10 on Normal, 8 on Easy and 15 on Hardcore. Level 5 reached the titan with 30 asteroids worth exactly 100 each on Normal (3000), 75 on Easy (2250) and 150 on Hardcore (4500), which fits big asteroids. Level 2 on Normal gave 510 for 15 asteroids, a mix of small and medium.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

Tester: Lance. Medium and big sizes were checked from the score totals, not word by word, and How to Play step 3 was not read in this run. Covered by `AsteroidScoringTest`.
</td>
</tr>
</table>

#### VT-28

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**VT-28: Change your own password**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>A logged-in player can change their password from STATS & SETTINGS. They need their current password, and the new one must follow the password rule. A player with parental controls also needs the parent password, and typing it does not unlock parent mode.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Log in as `kid2` (no parental controls). STATS & SETTINGS → CHANGE PASSWORD.<br>2. Wrong current password → SAVE.<br>3. Right current password, new password `weak` → SAVE.<br>4. New `n3w!pa$s`, confirm `n3w!pa$t` → SAVE.<br>5. Confirm `n3w!pa$s` → SAVE.<br>6. Log out. Log in with the old password, then the new one.<br>7. Log in as `kid1` (parental controls) and open CHANGE PASSWORD. Enter a valid new password with parent password `nope`, then `teach`.<br>8. Open PARENT / TEACHER MENU.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

Example `data/` folder (kid1, kid2, parent password `teach`).
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

1: no parent password field for kid2. 2: "Your current password is wrong." 3: the password rule. 4: "New passwords don't match." 5: "PASSWORD CHANGED". 6: the old password fails, the new one works. 7: "Parent password (required)" is shown; `nope` gives "Wrong parent password. Your account has parental controls, so a parent must agree.", `teach` changes it. 8: the parent password is still asked for.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Validation test (black box: equivalence classes)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Account management; parental controls</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Manual (AccountManagerTest.changeOwnPasswordReportsEachProblem, controlledPlayerChangesOwnPasswordWithParentPassword, uncontrolledPlayerChangesOwnPasswordWithoutParent)</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-05</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

Every step gave the expected message. kid2's old password was refused and `n3w!pa$s` logged in. kid1 needed the parent password: `nope` was refused, `teach` worked, and PARENT / TEACHER MENU still asked for the password afterwards. Both `credentials.json` files held the new passwords. 15 of 15 checks passed.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance. New in the 2026-12-05 code.</td>
</tr>
</table>

#### VT-29

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**VT-29: Example save data loads**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

The submission includes an example `data/` folder: a parent password and two players with saved progress, statistics and high scores. The game should load all of it without any setup.
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Start the game with the example `data/` folder in the project folder.<br>2. Open HIGH SCORES.<br>3. Open PARENT / TEACHER with `teach`.<br>4. Log in as `kid1` / `typ!ng#1`. Check the player screen, STATS & SETTINGS → LIFETIME and SELECT LEVEL, then start a level.<br>5. Log in as `kid2` / `typ!ng#2` and check the same screens.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

A clean copy of the example `data/` folder.
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>2: level 1 lists kid2 330 and kid1 248. 3: kid1 "Level 4 of 5", 2,393, "60 min daily"; kid2 "Level 2 of 5", 330, "none". 4: kid1 has 2,393 points, levels 1–3 CLEARED and Neptune UNLOCKED, and LIFETIME shows Best WPM 31, Accuracy 94%, Errors 38, Words typed 152, Time played 0h 21m, Bosses defeated 3. 5: kid2 has 330 points, Moon CLEARED and Mars UNLOCKED.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>Validation test (black box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Data: example save state and statistics (1.2 Data)</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Manual</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-05</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>Every value above matched. Level 1 started normally for kid1.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance.</td>
</tr>
</table>

---

## 6. System Testing

### Approach

System testing checks the game as a whole on the machines it will run on: Java 25 and JavaFX 25, the Maven wrapper, the file system where `data/` lives, the display and its scaling, and the keyboard. The tester only uses the built game and the README. The focus is end-to-end scenarios and non-functional requirements: Windows support, installing, saving across restarts, display, speed, stability and recovering from errors.

**Target platforms:**

| ID | Machine | OS | Java | Used in |
|----|---------|----|------|---------|
| P1 | Team laptop | Windows 11 23H2+ (64-bit) | JDK 25 | ST-01 to ST-06, ST-08 to ST-16 |
| P2 | Lab PC | Windows 10 22H2 (64-bit) | JDK 25 | ST-01, ST-02, ST-04 |
| P3 | Team laptop | macOS 14+ | JDK 25 | ST-07 |
| P4 | Team PC / VM | Ubuntu 22.04+ | JDK 25 | ST-07 |

---

#### ST-01

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**ST-01: Build and run the JUnit suite on Windows**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>Checks that the project builds and that every automated test passes on Windows using only the Maven wrapper included in the repository (no separate Maven install).</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. On P1, clone the repository from GitLab.<br>2. Open Command Prompt in the project folder.<br>3. Run `mvnw.cmd clean test`.<br>4. Repeat on P2.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

JDK 25 installed and `JAVA_HOME` set. Internet access for the first Maven download.
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

`BUILD SUCCESS`, with "Tests run: 277, Failures: 0, Errors: 0, Skipped: 0". No test leaves files in the project's `data/` folder.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>System test (black box, platform)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Runs on Windows; build from the repository</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Automated suite, started by hand</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>Not run yet</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Not run</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>Not run yet. Needs a Windows PC.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

The same command (`./mvnw clean test`) passed on Linux with OpenJDK 25.0.5 on 2026-12-05: 277 tests, 0 failures, BUILD SUCCESS, and no files left in the project's `data/` folder.
</td>
</tr>
</table>

#### ST-02

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**ST-02: Launch and play on Windows**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>Checks that the game starts and runs correctly on Windows 10 and 11. The window opens, everything is drawn correctly, keyboard input reaches the game, and the game closes cleanly.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. On P1, run `mvnw.cmd javafx:run`.<br>2. Check the window title, size and position, and the main menu with its credits.<br>3. Log in as `kid1` (example data) and play a level until it ends.<br>4. Open every screen once.<br>5. Close with EXIT → YES.<br>6. Repeat on P2.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>ST-01 passes.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>A window titled "METEOR STRIKE" opens centred on screen, at 1920×1080 or scaled down to fit. Fonts, asteroid and titan artwork and the planet tints show correctly. Typing works with no noticeable delay. Every screen opens. The game exits with no error in the console, and the Java process ends (check Task Manager).</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>System test (black box, platform)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Runs on Windows</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Manual</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>Not run yet</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Not run</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>Not run yet. Needs a Windows PC.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>None yet.</td>
</tr>
</table>

#### ST-03

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**ST-03: Windows file system: save folder and usernames**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

Checks how saving works with Windows file-system rules. The `data\` folder is created next to where the game was started. Each account gets `data\players\<name>\` with three JSON files. Names that differ only in case are treated as the same name. Windows reserved device names and names ending in a dot are rejected, or at least handled without a crash.
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Start the game from the project folder on P1. Create `kid1`, play one level, and open `data\players\kid1\` in File Explorer.<br>2. Try to create `KID1`.<br>3. Try to create `CON`, `NUL`, `COM1` and `AUX`, each with a valid password.<br>4. Try to create `kid.`<br>5. Restart the game and log in to every account that was created.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

ST-02 passes. Back up any existing `data\`.
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

1: `credentials.json`, `progress.json` and `statistics.json` exist and can be read in Notepad. 2: refused ("That username is taken or not allowed."). 3–4: each name is either refused with that message, or its folder is created and its login works after a restart. In every case there is no crash, no stack trace, and no folder that cannot be deleted. 5: every account created loads correctly.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>System test (black box, platform, boundary)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>NFR 14; runs on Windows</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Manual</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>Not run yet</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Not run</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>Not run yet. Needs a Windows PC.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

Risk found in code review: `JsonDataRepository.playerFolder` blocks `/ \ : * ? " < > |` and `..`, but **not** Windows reserved names (CON, NUL, COM1 to COM9, LPT1 to LPT9, AUX, PRN) or a trailing dot. Steps 3 and 4 may fail on Windows.
</td>
</tr>
</table>

#### ST-04

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**ST-04: Full playthrough as a new player (on Windows)**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>An end-to-end scenario that uses every major feature in the order a real player would: first launch, set up parental controls, create a child account, How to Play and tutorial, levels 1–5 each with its titan, power-ups, high scores and statistics.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Fresh `data\`. Start the game.<br>2. LOG IN → CREATE ACCOUNT `kid1` with "Enable parental controls" and parent password `teach`.<br>3. Log in. Go through HOW TO PLAY (6 steps) → TRY IT! → finish the tutorial.<br>4. START LEVEL 1 → beat the Moon Titan → NEXT LEVEL, and so on through level 4 (use RETRY when a level is lost).<br>5. On level 5, use each power-up and defeat the Titan King.<br>6. Check HIGH SCORES (all 5 tabs), STATS &amp; SETTINGS (SESSION and LIFETIME) and SELECT LEVEL.<br>7. PARENT / TEACHER → check kid1's row and VIEW STATS &amp; PROGRESS.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>ST-02 passes. Easy difficulty, so the run fits in one session.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>Every step works without errors. Each level clear shows "Game successfully saved". After level 5: "You beat the Titan King and cleared every planet!". HIGH SCORES lists kid1 on every level. LIFETIME shows Bosses defeated 5 and Boosters used matches the power-ups used. Level select shows all 5 planets CLEARED. The parent table shows "Level 5 of 5" and the total score.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>System test (black box: end-to-end use-case scenario)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>All main functional requirements (see the traceability table in section 7)</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Manual</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>Not run yet</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Not run</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>Not run yet. Needs a Windows PC.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

An equivalent run on Linux passed on 2026-12-04: tutorial, level 1, Mars Titan, and the Titan King beaten on Easy ('You beat the Titan King and cleared every planet!'), with every save message shown and all 5 planets CLEARED; LIFETIME showed Bosses defeated 5. Levels 3 and 4 were unlocked by editing `progress.json` to save time, so the whole run must be done on Windows.
</td>
</tr>
</table>

#### ST-05

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**ST-05: Data survives restarts and closing the window**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>Checks that every kind of saved data (accounts, progress, statistics, settings, high scores, parental password, play-time limits and play hours) is still there after the game is closed with the window's X button and started again.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. After ST-04, change Sound to OFF and difficulty to NORMAL.<br>2. Close the window with the X button (not the in-game Exit).<br>3. Start the game again and log in as kid1.<br>4. Check the menu, STATS & SETTINGS (LIFETIME and settings), HIGH SCORES, SELECT LEVEL and the parent table.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>ST-04 is done.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

Every value is the same as before closing. Sound OFF and NORMAL are still selected. The parent password `teach` still works.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>System test (black box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>FR 76–78 (saving)</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Manual</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass (partial, Linux)</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

More than 8 separate runs of the game used the same `data/` folder. Accounts, progress, statistics, settings, high scores, the parent password, time limits and play hours were all still there after each restart.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance. The X button was not tested (no window manager on the virtual display). Run steps 1–4 on Windows.</td>
</tr>
</table>

#### ST-06

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**ST-06: Exit dialogs**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>Both EXIT buttons ask "ARE YOU SURE?" before closing. On the player screen the question is "Do you want to exit the game?" and YES saves once more, then closes. On the main menu it is "Exit Meteor Strike?". NO or Esc keeps the game open.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Player screen: EXIT → NO, then EXIT → Esc.<br>2. Change a setting, then EXIT → YES. Restart and check the setting.<br>3. Main menu (nobody logged in): EXIT → NO, then EXIT → YES.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

Logged in as `kid2` (example data).
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>1: the dialog closes and the player screen stays. 2: the game closes and the setting is kept. 3: "Exit Meteor Strike?"; NO keeps the menu, YES closes the game.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>System test (black box)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Saving; exiting the game</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Manual</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-05</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass (Linux)</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

Player screen: 'ARE YOU SURE?' / 'Do you want to exit the game?'. NO and Esc both closed it and START NEW GAME was still there. After choosing HARDCORE, YES closed the game and `progress.json` held `"difficulty": "HARDCORE"`. Main menu: 'Exit Meteor Strike?'; NO kept the menu, YES closed the game.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance. The setting was checked in the file, not by restarting. Still to run on Windows.</td>
</tr>
</table>

#### ST-07

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**ST-07: Runs on macOS and Linux**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>Checks that the same build runs on the secondary platforms with no code changes.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

On P3 (macOS) and P4 (Ubuntu): 1. `./mvnw clean test`. 2. `./mvnw javafx:run`. 3. Create an account, play level 1, and check `data/players/`.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

JDK 25 installed. `chmod +x mvnw` if needed.
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

The tests pass. The game runs the same as on Windows, with saves in `data/`.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>System test (black box, platform)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Portability</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Manual</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-05</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass (Linux); macOS not run</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

Ubuntu 24.04 with OpenJDK 25.0.5: `./mvnw clean test` gave 277 tests, 0 failures, BUILD SUCCESS. On 2026-12-05 the newest code also started with `./mvnw javafx:run`. The game ran on a 1920×1080 virtual display and saved to `data/players/`.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance. macOS has not been run.</td>
</tr>
</table>

#### ST-08

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**ST-08: Screen sizes, Windows scaling, resizing and full screen**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>The game is designed at 1280×720 and scaled to fit the window. Checks that it stays readable and keeps its 16:9 layout (black bars where needed) at different resolutions and Windows scaling levels, when the window is resized, and in F11 full screen.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

On P1:<br>1. At 1920×1080 and 100% scaling, start the game.<br>2. Set Windows display scaling to 150%, then 1366×768 at 100%, and restart each time.<br>3. Drag the window to its minimum size (640×360), then maximise it.<br>4. Press F11 during gameplay, then press it again.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>ST-02 passes.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>The window always fits on screen. Nothing is cut off or overlaps. Text is readable at every size. Resizing keeps the 16:9 layout with black bars. F11 enters and leaves full screen, and gameplay continues normally.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>System test (black box, platform)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Display / usability</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Manual</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>Not run yet</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Not run</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>Not run yet. Needs a Windows PC.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>None yet.</td>
</tr>
</table>

#### ST-09

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**ST-09: Performance under the heaviest load**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>Checks that animation and typing stay smooth in the most demanding case: level 5 on Hardcore during the boss fight, with the most asteroids, explosions and floating text on screen.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. On P1, open Task Manager.<br>2. Play level 5 on Hardcore into the Titan King fight.<br>3. Type as fast as possible for 2 minutes. Use Mega Blast when the screen is full.<br>4. Note CPU and memory use, and any stutter or input lag.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>Level 5 unlocked.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>Animation looks smooth (about 60 fps, with no visible pauses). Each letter is highlighted as soon as it is typed. CPU use stays reasonable (under about 50% of one core on P1).</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>System test (black box, non-functional: performance)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Performance</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Manual</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>Not run yet</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Not run</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>Not run yet. Needs a Windows PC.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

`GameScreen` caps a frame's time step at 0.05 s, so a slow frame cannot make asteroids jump past the planet.
</td>
</tr>
</table>

#### ST-10

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**ST-10: Long-session stability**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>Checks that the game can run for a long time without slowing down, using more and more memory, or failing. Restarts, retries and screen changes create and throw away many objects, so leaks would show up here.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. On P1, start the game and note the memory use in Task Manager.<br>2. For 30 minutes, play levels and use RETRY, RESTART LEVEL, QUIT TO MENU, HOW TO PLAY and the HIGH SCORES screen many times.<br>3. Note the memory use every 10 minutes.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>ST-02 passes.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>Memory levels off and does not keep growing. There is no slowdown or error. Earlier animations (the How to Play animations and the game timer) stop when their screen is left, so CPU drops on the menu.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>System test (black box, non-functional: reliability)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Reliability</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Manual</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>Not run yet</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Not run</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>Not run yet. Needs a Windows PC.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>None yet.</td>
</tr>
</table>

#### ST-11

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**ST-11: The save folder cannot be written**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>Checks the error handling when Windows does not allow writing to the save folder. The game should report the problem ("Could not save the game") instead of crashing.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. On P1, log in and start level 1.<br>2. While playing, in File Explorer deny write permission on `data\players\<user>` (Properties → Security → Deny Write).<br>3. Finish the level.<br>4. Change a setting and use EXIT → YES.<br>5. Restore the permission. As a separate run, make the whole `data\` folder read-only before starting the game.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

A backup of `data\`.
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>3: the end-of-level dialog shows "Could not save the game", and the buttons still work. 4: the game exits without a crash dialog. 5: the game starts or shows a clear error message. It does not crash silently.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>System test (black box: error recovery)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>NFR 26</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Manual</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>Not run yet</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Not run</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>Not run yet. Needs a Windows PC.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

Risk found in code review: at start-up `GameData.init()` → `JsonDataRepository` throws `UncheckedIOException` if `data\players` cannot be created, and nothing catches it. Step 5 may fail.
</td>
</tr>
</table>

#### ST-12

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**ST-12: The same save data is used however the game is started**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

The save path `data` is relative to the working directory. Checks that a player's saves are found whether the game is started with `mvnw.cmd javafx:run` from the project folder or from IntelliJ.
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Start with `mvnw.cmd javafx:run` from the project folder and create `kid9`.<br>2. Close the game. Start it from IntelliJ (`Launcher`) with the default run configuration.<br>3. Log in as `kid9`.<br>4. Start `mvnw.cmd -f <path>\pom.xml javafx:run` from a different folder (for example `C:\`) and log in as `kid9`.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>ST-02 and ST-14 pass.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

`kid9` can log in each time. If step 4 creates a separate `data\` folder, this is recorded and the run location is documented in the README.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>System test (black box, installation and configuration)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Saving; installation</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Manual</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>Not run yet</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Not run</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>Not run yet. Needs a Windows PC.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>None yet.</td>
</tr>
</table>

#### ST-13

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**ST-13: Shared classroom computer (teacher and several students)**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>A realistic scenario with several users on one Windows PC. A teacher sets up three students, each student plays in turn, and the teacher checks progress and limits. Checks that accounts are kept separate and that parent mode is locked between users.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. Teacher: set the parent password and create `s1`, `s2` and `s3` with parental controls. Give `s3` a 1-minute daily limit and `s2` play hours that do not include the current time.<br>2. Each student logs in, plays one level, and logs out.<br>3. `s1` logs in and clicks PARENT / TEACHER.<br>4. `s3` tries to start a second level.<br>5. Teacher opens PARENT / TEACHER, views `s1`'s stats, resets `s2`'s statistics, removes `s3`'s limit and sets `s2` to ALLOW ANY TIME.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>

ST-02 passes. Fresh `data\`.
</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

2: `s2` sees "NOT PLAY TIME"; the others play, each sees only their own statistics, and the high-score table shows all students. 3: the password is required (parent mode was locked when the teacher left it). 4: "TIME'S UP". 5: the table shows each student's level and score, and the changes take effect.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>System test (black box: multi-user scenario)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Accounts; parental controls; play-time limits; play hours</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Manual</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>2026-12-04</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Pass (partial, Linux)</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>

Parent password `teach`, with kid1, kid2 and kid3 all shown to the parent. kid3's 1-minute limit blocked levels ('TIME'S UP'); kid2's 4 PM–8 PM hours gave 'NOT PLAY TIME'. The parent reset kid2's statistics and password, removed kid3's limit and set kid2 to any time, and each change took effect. After \< BACK the parent password was asked for again.
</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Tester: Lance. Run with 3 accounts across several game runs, not with s1–s3 on one Windows PC.</td>
</tr>
</table>

#### ST-14

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**ST-14: Run from IntelliJ IDEA on Windows**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>

Checks that a developer or marker can open the project in IntelliJ on Windows and run it with the Run button using `meteorstrike.Launcher`, without the "JavaFX runtime components are missing" error.
</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. On P1, open the project in IntelliJ IDEA (import it as a Maven project).<br>2. Open `Launcher.java` and click Run.<br>3. Also try running `Main.java` directly.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>JDK 25 configured as the project SDK.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

2: the game window opens normally. 3: it either runs, or shows the known JavaFX error, which is why `Launcher` exists. This is documented.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>System test (black box, platform)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Runs on Windows; build and run instructions</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Manual</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>Not run yet</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Not run</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>Not run yet. Needs a Windows PC.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>None yet.</td>
</tr>
</table>

#### ST-15

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**ST-15: Install and run on a clean Windows machine by following the README**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>Someone who has never seen the project (for example a TA) follows only the repository's README to install the requirements, build, test and run the game on a Windows PC with nothing set up. Also checks what happens with the wrong Java version.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

1\. On a Windows PC without the project, follow `README.md` step by step.<br>2. Run the tests and the game as the README describes.<br>3. Try `mvnw.cmd javafx:run` with JDK 21 set as `JAVA_HOME`.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>A Windows PC or VM with only a web browser and Git.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>1–2: the README is enough to get the game running (Java 25 requirement, commands, where saves go, the default parent setup). 3: the build stops with a clear error saying release 25 is needed, and the README explains how to fix it.</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>System test (black box, installation)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>Installation / documentation; runs on Windows</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Manual</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>Not run yet</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Not run</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>Not run yet. Needs a clean Windows PC.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>

The README was written on 2026-12-05. Its commands were checked on Linux: `mvnw clean compile`, `mvnw clean test` (277 passed), `mvnw javafx:run`, running `Launcher` and `mvnw javadoc:javadoc`. The Windows install steps (JDK 25, JAVA_HOME) have not been tried yet.
</td>
</tr>
</table>

#### ST-16

<table>
<tr>
<td>

**Test Case Name:**
</td>
<td>

**ST-16: Keyboard hardware and input edge cases**
</td>
</tr>
<tr>
<td>

**Test Case Description:**
</td>
<td>Checks that real keyboard behaviour is handled correctly: Caps Lock, the number pad for power-ups, holding a key down (auto-repeat), very fast typing, non-letter keys, and a non-English keyboard layout.</td>
</tr>
<tr>
<td>

**Test Steps:**
</td>
<td>

During level 1 on P1:<br>1. Turn Caps Lock on and type a word.<br>2. Use the number pad 1, 3 and 0.<br>3. Hold down a wrong letter for 2 s.<br>4. Press Space, Tab, `;` and arrow keys.<br>5. Switch Windows to the French (AZERTY) layout and type a word, then type `é`.
</td>
</tr>
<tr>
<td>

**Pre-Requisites:**
</td>
<td>Logged in. Power-up charges available.</td>
</tr>
<tr>
<td>

**Expected Results:**
</td>
<td>

1: accepted the same as lower case. 2: the same as the top-row keys (power-ups and pause). 3: each auto-repeated key counts as a wrong key (−5 each), and the score stops at 0. 4: ignored, with no penalty and no crash. 5: letters work by the character they produce, and `é` counts as a wrong letter.
</td>
</tr>
<tr>
<td>

**Test Category:**
</td>
<td>System test (black box, boundary / invalid input)</td>
</tr>
<tr>
<td>

**Requirement:**
</td>
<td>FR 3; FR 12; usability</td>
</tr>
<tr>
<td>

**Automation:**
</td>
<td>Manual</td>
</tr>
<tr>
<td>

**Date Run:**
</td>
<td>Not run yet</td>
</tr>
<tr>
<td>

**Pass/Fail:**
</td>
<td>Not run</td>
</tr>
<tr>
<td>

**Test Results:**
</td>
<td>Not run yet. Needs a Windows PC.</td>
</tr>
<tr>
<td>

**Remarks:**
</td>
<td>Holding a wrong key drains points quickly. Record whether this needs a fix.</td>
</tr>
</table>

---

## 7. Traceability (requirement → test cases)

| Requirement area | Unit (JUnit class) | Integration | Validation | System |
|------------------|--------------------|-------------|------------|--------|
| Main menu and credits (3.1.3) | CreditsTest | IT-16 | VT-25 | ST-02 |
| Account creation and password rules | AccountManagerTest, JsonDataRepositoryTest, CredentialsTest | IT-08, IT-18 | VT-01, VT-03 | ST-03, ST-04 |
| Login / logout | AccountManagerTest | IT-08, IT-17 | VT-02 | ST-04, ST-05 |
| Change your own password | AccountManagerTest | IT-08, IT-09 | VT-28 | ST-04 |
| Typing and targeting asteroids (FR 3) | AsteroidTest, GameLoopTest | IT-01, IT-19 | VT-04 | ST-04, ST-09 |
| Scoring, size by word length, penalty (FR 12, FR 80–82) | ScoreTest, AsteroidScoringTest | IT-01, IT-15 | VT-05, VT-27 | ST-04 |
| Shield, status bar, game over (FR 13) | PlanetTest, GameLoopTest | IT-03, IT-19 | VT-06 | ST-04 |
| Level clear, unlocking, level select (FR 8) | LevelTest, ProgressTest, LevelSaverTest | IT-11, IT-20 | VT-07, VT-08 | ST-04 |
| Difficulty and speed-up (FR 4) | LevelTest, GameLoopTest, AsteroidScoringTest | IT-02, IT-04, IT-15 | VT-09 | ST-09 |
| Power-ups (FR 9, FR 10, FR 14) | PowerUpInventoryTest, GameLoopTest | IT-05 | VT-10, VT-11 | ST-04 |
| Titan fights (FR 119–125) | BossTest, GameLoopTest, LevelTest | IT-06 | VT-12 | ST-04, ST-09 |
| Pause / restart / quit (FR 23) | GameLoopTest | IT-07, IT-19 | VT-13 | ST-04 |
| Tutorial and How to Play (FR 51) | GameLoopTest, LevelSaverTest | IT-02, IT-12 | VT-14 | ST-04 |
| Autosave after a level (FR 76–78) | LevelSaverTest | IT-11, IT-12, IT-20 | VT-15 | ST-05, ST-06 |
| High scores (FR 83, FR 84) | HighScoreBoardTest, LevelSaverTest | IT-10, IT-11, IT-21 | VT-16 | ST-04 |
| Statistics (FR 102–108) | StatisticsTest, ScoreTest | IT-11, IT-20 | VT-17 | ST-04 |
| Parental password / parent mode (3.1.12) | GlobalSettingsTest, AccountManagerTest | IT-09, IT-22 | VT-18, VT-19 | ST-13 |
| Play-time limits | CredentialsTest, AccountManagerTest | IT-09, IT-24 | VT-20 | ST-13 |
| Allowed play hours | PlayWindowTest | IT-14, IT-24 | VT-26 | ST-13 |
| Settings (sound, default difficulty) | ProgressTest | IT-23 | VT-21 | ST-05 |
| Keyboard-only navigation | none (GUI) | IT-19 | VT-22 | ST-02, ST-08 |
| Saving robustness, no crash (NFR 26) | JsonDataRepositoryTest | IT-13 | VT-23 | ST-11, ST-12 |
| Windows-safe usernames (NFR 14) | JsonDataRepositoryTest | IT-13 | VT-24 | ST-03 |
| Runs on Windows | none | none | none | ST-01, ST-02, ST-03, ST-14 |
| Word bank (word tiers, no repeats) | WordBankTest | IT-02 | VT-04, VT-27 | ST-10 |
| Example save data (1.2 Data) | none | IT-13 | VT-29 | ST-02, ST-15 |

---

## 8. Why this plan is enough

* **Every class is tested at the right level.** All 20 back-end classes with behaviour, plus `Credits`, have JUnit tests (277 tests in 21 classes). The enums, record and interface are covered through the classes that use them. The JavaFX classes are covered by the manual tests.
* **Every connection is tested.** The integration cases follow the dependency graph bottom-up, so every link is used at least once: model → `GameLoop`, model → `JsonDataRepository` → `AccountManager` → `LevelSaver`, and back end → `GameData` → each screen.
* **Every requirement is traced.** Section 7 maps each requirement area to at least one validation and one system test, and each validation test has a clear pass/fail check.
* **Both kinds of bug are targeted.** White-box tests find logic mistakes (wrong branch, off-by-one, missing check). Black-box tests find missing or misunderstood requirements, usability problems and platform problems the code can't show.
* **Windows gets its own tests:** building, launching, the save folder, Windows file names, scaling and running from IntelliJ.
* **We say what we don't cover** (sections 1.2 and 1.3) instead of leaving it out silently.

---

## 9. Where we are (2026-12-05)

| Level | Cases | Run | Passed | Failed | Not run |
|-------|-------|-----|--------|--------|---------|
| Unit (JUnit tests) | 277 | 277 | 277 | 0 | 0 |
| Integration | 24 | 24 | 24 (1 partial) | 0 | 0 |
| Validation | 29 | 29 | 27 (10 partial) | 2 (VT-17, VT-21) | 0 |
| System | 16 | 4 | 4 (partial or Linux only) | 0 | 12 (need Windows or real hardware) |

* All 277 JUnit tests pass on the newest code, which covers IT-01 to IT-15.
* Every manual case so far was run on Linux (see 2.3). **They all still need a Windows run**, and 12 system tests can only be done on Windows or real hardware.
* "Partial" means some steps couldn't be done in that run; the Remarks say which, and which JUnit tests cover them.

**Still failing:**

* **VT-17:** "Total points" means different things on SESSION and LIFETIME.
* **VT-21:** the game has no sound, even though there is a Sound setting.

**Worth a look (not failures):** damaged save files are reset without telling the player (VT-23); the parent password also logs into any player account (VT-18); if you stop typing in a titan fight the shield can run out in under 15 s (VT-12); the credits say "Team 1" on the main menu but "Group 1" on the player screen (VT-25).