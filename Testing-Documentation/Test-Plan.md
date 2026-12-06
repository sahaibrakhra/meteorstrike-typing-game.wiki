**# 1.3 Test Plan — Meteor Strike**

This page is Group 1's test plan for **\*\*Meteor Strike\*\***, our JavaFX typing game where you protect a planet by typing the words on falling asteroids. It says what we test, how, and why we think that is enough.

| Section | What it covers | Technique | How it runs |

|---|---|---|---|

| \[3. Unit Testing\](#3-unit-testing) | Each back-end class in \`meteorstrike.logic\` on its own, plus \`Credits\` | White box, plus black-box partitions | 277 JUnit 5 tests |

| \[4. Integration Testing\](#4-integration-testing) | Units joined bottom-up, up to the JavaFX screens | Mostly white box | 3 JUnit + 1 manual |

| \[5. Validation Testing\](#5-validation-testing) | The main requirements, checked in the finished game | Black box | Manual, backed by JUnit |

| \[6. System Testing\](#6-system-testing) | The whole game on real machines, Windows first | Black box | Manual |

**---**

**## 1. Scope**

**### 1.1 What we test**

The final game: the JavaFX front end (\`Main\`, \`Screens\`, \`GameScreen\`, \`GameData\`, \`Ui\`, \`Sprites\`, \`AsteroidSprite\`, \`TutorialAnims\`, \`Credits\`, \`Launcher\`) on top of the back end (\`meteorstrike.logic\`). Everything a player, parent or teacher can reach from the screen is in scope. The unit tests (section 3) cover the rules behind all of it; the manual cases below follow the main paths through the game.

\* **\*\*Main menu:\*\*** LOG IN, HIGH SCORES, HOW TO PLAY, PARENT / TEACHER, EXIT, and the credits.

\* **\*\*Accounts:\*\*** create an account, log in and out, show or hide the password, change your own password.

\* **\*\*Gameplay:\*\*** typing to destroy asteroids; points by word length (small 10, medium 50, big 100, × 0.75 / 1 / 1.5 for Easy / Normal / Hardcore; −5 per wrong key); the shield; losing and clearing a level; speed-up; pause, restart and quit.

\* **\*\*Levels:\*\*** the tutorial (needs a login, shield can't break), levels 1–5 (Moon to Titan), unlocking, level select and the three difficulties.

\* **\*\*Power-ups:\*\*** Slow Time (\`1\`), Grapeshot (\`2\`) and Mega Blast (\`3\`), up to 3 of each, plus the free Mega Blast and the guaranteed power-up.

\* **\*\*Titan fights\*\*** at the end of every level.

\* **\*\*Saving:\*\*** autosave after each level, and a save when you exit.

\* **\*\*High scores:\*\*** top ten per level, viewable without logging in.

\* **\*\*Statistics and settings:\*\*** session and lifetime stats, Sound ON/OFF, default difficulty.

\* **\*\*Parent / teacher mode:\*\*** the parent password, the table of all accounts, viewing stats, creating accounts, resetting passwords, stats and high scores, play-time limits and play hours.

\* **\*\*How to Play:\*\*** six animated steps and TRY IT!.

\* **\*\*Example data:\*\*** the \`data/\` folder we ship with two players and a parent password (VT-05).

**### 1.2 Back-end code the game does not use**

This code has unit tests only, because no screen reaches it:

| Code | Why it has no GUI test |

|---|---|

| \`AccountManager.changeUsername(...)\` | Players can change their password (VT-04), but not their username. |

| \`Progress.Settings.musicEnabled\` | Saved, but there is no music. |

| \`Progress.Settings.soundEnabled\` | The Sound toggle is saved, but the game has no sound effects (sound is not one of our requirements). |

| \`Statistics.highestLevel\`, \`Statistics.levelPeakWpm\` | Saved, but not shown anywhere. |

| \`GameState.MENU\`, \`Boss.setPosition(...)\`, \`Planet.setMaxPlanetShield(...)\`, \`PowerUpInventory.cancelSlowTime()\` | Never called by the UI. |

**### 1.3 Out of scope**

\* Pixel-perfect checks of the artwork and animations. We look at them during the system tests.

\* Automated GUI testing (such as TestFX). The course doesn't require it, and the main screens have manual tests.

\* Protecting the \`data/\` folder from someone who can open it. Passwords are plain JSON on purpose; this is a classroom game.

**---**

**## 2. Approach**

**### 2.1 White box and black box**

We use both, because they catch different bugs.

\* **\*\*White box\*\*** (unit and integration tests): cases come from the code. We cover every branch, guard clause and exception, and the boundaries in the constants: shield 1 → 0, 3 power-up charges, 10 vs 11 high scores, 5 vs 6 password characters, and the day or week roll-over of play-time limits.

\* **\*\*Black box\*\*** (validation and system tests): cases come from the requirements and use cases, not the code. We use equivalence classes (valid or invalid passwords, locked or unlocked levels), boundary values (exactly 10 asteroids to reach the titan) and end-to-end scenarios. The Windows requirement is tested here too (ST-01).

Each case's **\*\*Test Category\*\*** says which one it uses.

**### 2.2 Order**

1\. **\*\*Unit:\*\*** every public back-end method, with JUnit 5.

2\. **\*\*Integration:\*\*** bottom-up, with JUnit classes as drivers, then the screens by hand (\[section 4\](#4-integration-testing)).

3\. **\*\*Validation:\*\*** each requirement through the GUI, the way a user would.

4\. **\*\*System:\*\*** the whole game on Windows 10/11 with JDK 25 (so far run on Linux).

**### 2.3 Environment and test data**

| Item | Value |

|---|---|

| Build | Java 25, Maven wrapper (\`mvnw\` / \`mvnw.cmd\`) |

| Libraries | JavaFX 25, Gson 2.13.2 |

| Tests | JUnit Jupiter 5.13.4, Surefire 3.5.2 |

| IDE | IntelliJ IDEA (run \`Launcher\`) |

| Target OS | Windows 10 and 11 (64-bit); also macOS 14+ and Ubuntu 22.04+ |

| Test data | JUnit uses \`@TempDir\` folders and the word files in \`src/test/resources/words/\`. Manual tests use the example \`data/\` folder from the repository (kid1, kid2, parent password \`teach\`) or start with no \`data/\` folder when the case says so. Keep a clean copy of the example folder, because playing changes it. |

**\*\*How the manual results were produced.\*\*** Lance ran them on Linux (Ubuntu 24.04, OpenJDK 25.0.5, JavaFX 25) on a 1920×1080 screen, using a script that pressed the keys, clicked and read the text on screen. No game code was changed for testing. IT-04, VT-01, VT-02 and VT-03 were run on 2026-12-04; the 2026-12-05 code only changed the Exit dialog and added Change Password, so ST-02, VT-04 and VT-05 were run on 2026-12-05. ST-01 is the Windows run and is still to do.

**### 2.4 Entry and exit criteria**

\* **\*\*Entry:\*\*** the code compiles, \`mvnw test\` runs and the game starts.

\* **\*\*Exit:\*\*** all JUnit tests pass; every case has been run on the final build; no must-have requirement fails (a known minor failure needs a remark); at least one Windows system test passes.

**### 2.5 Recording results**

Every case uses the course template. Whoever runs a case fills in Date Run, Pass/Fail, Test Results and Remarks, and puts their name in Remarks. A failure gets an issue number. Requirement numbers (FR 8, NFR 26, …) come from the code's Javadoc where it names them; otherwise the requirement is named by feature.

**---**

**## 3. Unit Testing**

**### Approach**

Unit tests check each class in \`meteorstrike.logic\` on its own. That package holds all of the game's rules: gameplay (\`GameLoop\`, \`Asteroid\`, \`AsteroidSize\`, \`Planet\`, \`Score\`, \`Level\`, \`Difficulty\`, \`Boss\`, \`PowerUpInventory\`, \`WordBank\`), accounts and parental controls (\`AccountManager\`, \`Credentials\`, \`PlayWindow\`, \`GlobalSettings\`), player data (\`Progress\`, \`Statistics\`, \`HighScoreBoard\`, \`HighScoreEntry\`, \`Account\`) and saving (\`JsonDataRepository\`, \`LevelSaver\`). We kept JavaFX out of these classes on purpose. The screen only passes the frame time to \`GameLoop.tick(double)\` and each key to \`GameLoop.handleKey(char)\`, so every rule can be tested quickly without opening a window. \`Credits\` is the one UI class with a unit test; it has no JavaFX either, so \`CreditsTest\` can check the credit text.

We tested every important public method: constructors (including bad arguments), anything that changes state, and anything the screens rely on. Getters are checked along the way, and the small types (\`PowerUp\`, \`GameState\`, \`LevelSummary\`) through the classes that use them. The other JavaFX classes need a running window and someone looking at it, so they are tested by hand in sections 4–6.

The tests use JUnit 5 (Jupiter 5.13.4), run by Maven Surefire. \`@BeforeEach\` gives each test a fresh object, \`@TempDir\` gives the saving tests a throwaway folder so they write real JSON without touching anyone's \`data/\`, \`assertThrows\` checks the guard clauses, and \`assertEquals\` with a delta compares speeds, WPM and multipliers. To make results repeatable, \`GameLoop\` takes a seeded \`Random\` (and one test uses a \`Random\` that never rolls a power-up, to prove the guaranteed one), \`WordBank\` loads small word files from \`src/test/resources/words/\` (including deliberately broken ones), and the date and time rules take a fixed \`LocalDate\` or \`LocalTime\` instead of reading the clock.

**\*\*White box.\*\*** At least one test per branch. For example:

\* \`GameLoop.checkWinOrLose\`: losing is checked before winning, and the goal → titan → cleared path;

\* \`GameLoop.typeLetter\`: no target, wrong letter, word finished, Grapeshot armed, titan fight;

\* \`GameLoop.updatePityMegaBlast\`: every condition for the free Mega Blast;

\* \`WordBank.getRandomWord\`: the no-repeat loop still ends when every word is recent.

**\*\*Boundaries.\*\*** Shield 1 → 0 and below 0; word length 5/6 and 8/9; the 3-charge and on-screen caps; 10 high scores; levels −1 and 6; the first and last minute of play hours and windows past midnight; WPM before 1 s; the score floor at 0; day 1 and day 7 of a play-time period; the titan's attack just before and after 10 s.

**\*\*Black box.\*\*** One value from each equivalence class: valid and invalid passwords, safe and Windows-invalid usernames, existing and missing accounts, tutorial and titan levels, the three difficulties, good and bad typed times, parent and player callers. Some tests load the example JSON from our design document and check the saved field names. Corrupt files are written on purpose to check that the game falls back to defaults instead of crashing (NFR 26).

Every bug we fix gets a regression test first, and all tests must pass before a merge into \`main\`.

**### How to run**

\`\`\`bash

./mvnw test

\`\`\`

\`\`\`bash

mvnw.cmd test

\`\`\`

To run with coverage in IntelliJ, right-click \`src/test/java\` and choose **\*\*Run 'All Tests' with Coverage\*\***.

**### Test classes**

| Test class | Class under test | Tests | What is covered (main white-box / boundary cases) |

|---|---|---|---|

| \`AsteroidTest\` | \`Asteroid\` | 4 | Falling, typing progress, redirect reaching its target, empty word rejected |

| \`AsteroidScoringTest\` | \`AsteroidSize\`, \`Difficulty\`, \`Score\`, \`GameLoop\` | 4 | Size from word length (5/6 and 8/9 boundaries), point multipliers 0.75/1.0/1.5, rounding, the loop uses both |

| \`PlanetTest\` | \`Planet\` | 15 | Full shield at start, damage, shield 1 → 0 boundary, clamping at 0, setters, invalid max/shield/damage |

| \`ScoreTest\` | \`Score\` | 11 | 10/50/100 points, −5 penalty, floor at 0, WPM = (chars/5)/min, WPM is 0 before 1 s, accuracy %, summary, reset |

| \`LevelTest\` | \`Level\` | 17 | Settings for each level, tutorial = 0 with no titan, a titan on levels 1–5, tier 4 on level 5, multipliers, on-screen cap and minimum by difficulty, power-up chance, free Mega Blast off only on Hardcore, out-of-range levels |

| \`BossTest\` | \`Boss\` | 18 | A named titan per level, WPM targets (level + 12), Normal halfway between Easy and Hardcore, health from the target WPM, invalid arguments, attack cooldown, damage clamp at 0, health fraction, reset |

| \`PowerUpInventoryTest\` | \`PowerUpInventory\` | 15 | Collect up to 3, NONE/null ignored, use spends a charge, Slow Time timer starts, runs, restarts and can be cancelled, key mapping 1/2/3, reset |

| \`WordBankTest\` | \`WordBank\` | 15 | Tiers, lowercase words, blank lines, missing or malformed files, invalid tier, no repeat within 20 words, duplicates do not hang |

| \`GameLoopTest\` | \`GameLoop\` | 55 | Spawning, on-screen cap and minimum, falling, targeting, upper case, damage, game over, clear after the titan, pause and the \`0\` key, every power-up, Grapeshot area blast, free Mega Blast, guaranteed power-up, titan fight, tutorial, speed-up, restart |

| \`CredentialsTest\` | \`Credentials\` | 11 | Password check, play-time limit, daily and weekly roll-over, JSON field names, old JSON defaults to DAILY |

| \`PlayWindowTest\` | \`PlayWindow\`, \`Credentials\`, \`AccountManager\` | 10 | Window boundaries, over midnight, parsing typed times, bad times, formatting, saved per account, parent only |

| \`GlobalSettingsTest\` | \`GlobalSettings\` | 5 | No password by default, verify or reject, JSON from the design doc |

| \`ProgressTest\` | \`Progress\` | 7 | Defaults, unlocking the next level, best-score rule, difficulty, JSON from the design doc |

| \`StatisticsTest\` | \`Statistics\` | 7 | Time-weighted average WPM and accuracy, peak WPM, no divide-by-zero, counters, reset |

| \`HighScoreEntryTest\` | \`HighScoreEntry\` | 1 | Constructor and getters |

| \`HighScoreBoardTest\` | \`HighScoreBoard\` | 10 | Sorted highest first, top-ten trimming, separate levels, reset to defaults, defensive copy, rename, a player's best on the table |

| \`AccountTest\` | \`Account\` | 1 | Getters return the same parts |

| \`JsonDataRepositoryTest\` | \`JsonDataRepository\` | 20 | Save and load round trips, three files per account, case-insensitive names, unsafe or Windows-invalid names, rename, corrupt files |

| \`AccountManagerTest\` | \`AccountManager\` | 34 | Create and login, password rules, duplicates, parental password override and rules, parent-only actions, parent manages every account, statistics reset clears best scores, play-time limits, changing your own password (with the parent password when needed), change username (back-end only) |

| \`LevelSaverTest\` | \`LevelSaver\` | 11 | Unlock on clear, no unlock on loss, replay, max level, statistics, high-score rule (best on the table), score shows after a reset, tutorial, preconditions |

| \`CreditsTest\` | \`Credits\` (UI package, no JavaFX) | 6 | Team line, term, course line, all five developers by full name, "A, B and C" joining |

| **\*\*Total\*\*** | | **\*\*277\*\*** | |

**### Latest run**

| Date run | Environment | Result |

|---|---|---|

| 2026-12-04 | \`mvnw clean test\`, Linux, OpenJDK 25.0.5 | 274 of 274 passed |

| 2026-12-05 | Newest code (adds Change Password): \`mvnw clean test\`, Linux, OpenJDK 25.0.5 | **\*\*277 of 277 passed\*\***, BUILD SUCCESS, no \`data/\` folder left behind |

**### Methods tested only indirectly**

\* **\*\*\`Asteroid\`:\*\*** \`hasReachedPlanet\`, \`setSpeedMultiplier\`, \`getSpeedMultiplier\`, \`distanceTo\` and \`resetTyping\` run in every \`GameLoopTest\` that moves asteroids or uses a power-up.

\* **\*\*\`PowerUp\`:\*\*** \`canSpawnOn\`, \`isTimed\` and \`getSpeedFactor\` run in \`PowerUpInventoryTest\` and \`GameLoopTest.canUsePowerUpRules\`.

\* **\*\*\`Planet\`:\*\*** \`reset\` runs in \`GameLoopTest.restartResetsEverything\`.

\* **\*\*\`GameData\`:\*\*** part of the UI, so it is covered by the manual test IT-04 and the validation tests.

**---**

**## 4. Integration Testing**

**### Strategy: bottom-up integration**

We built and unit tested the model classes first, while the screens were still being designed, so bottom-up was the natural order: each new layer was joined to layers that already worked.

\`\`\`

Layer 4  JavaFX screens        Main, Screens, GameScreen, Ui, Sprites, AsteroidSprite, TutorialAnims

                                        │  (manual test IT-04)

Layer 3  UI ↔ back-end bridge   GameData  (owns the repository, AccountManager, LevelSaver, WordBank)

                                        │

Layer 2  Subsystems             GameLoop (game engine)        AccountManager → LevelSaver

                                        │  (JUnit drivers IT-01 … IT-03)

Layer 1  Model / persistence    Asteroid, AsteroidSize, Planet, Credentials, PlayWindow, Progress,

                                Score, Difficulty, Level, Boss, Statistics, HighScoreBoard,

                                PowerUpInventory, WordBank     GlobalSettings, JsonDataRepository

\`\`\`

**\*\*How each step was done:\*\***

1\. **\*\*Model → game engine (IT-01, IT-02).\*\*** \`GameLoopTest\` is the driver. It builds real \`Level\`, \`Planet\`, \`WordBank\` and \`Boss\` objects and calls \`tick()\` and \`handleKey()\` the way the screen does. No stubs are needed because everything underneath is real and already tested. A seeded \`Random\` and a fixed word file keep the results repeatable.

2\. **\*\*Model → saving (IT-03).\*\*** The data classes are joined to \`JsonDataRepository\`, then \`AccountManager\`, then \`LevelSaver\`. \`LevelSaverTest\` is the driver and works in a \`@TempDir\`, so real files are written and read back.

3\. **\*\*Back end → \`GameData\` → screens (IT-04).\*\*** Added last, with the tester as the driver: use one connection at a time, then check the screen and the JSON files in \`data/\`.

Because everything below has already passed, a bug found in a manual UI test is almost always in \`GameData\` or the screen itself.

**---**

**### Automated integration tests (JUnit drivers)**

**#### IT-01**

\<table\>

\<tr\>

\<td\>\<strong\>Test Case Name:\</strong\>\</td\>

\<td\>\<strong\>IT-01: Typing input → GameLoop → Asteroid → Score\</strong\>\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Case Description:\</strong\>\</td\>

\<td\>Checks that a key passed to \<code\>GameLoop.handleKey\</code\> locks onto the right \<code\>Asteroid\</code\>, advances its typed count and destroys it when the word is finished, and that \<code\>Score\</code\> records the points and keystrokes.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Steps:\</strong\>\</td\>

\<td\>1. Driver builds \<code\>GameLoop(Level 1, NORMAL, WordBank(test_words), Planet, 800, 500, Random(42))\</code\>.\<br\>2. \<code\>tick()\</code\> until an asteroid spawns.\<br\>3. Type its first letter and check that \<code\>getTarget()\</code\> is that asteroid.\<br\>4. Type the rest of the word.\<br\>5. Type the same word in upper case on a new asteroid.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Pre-Requisites:\</strong\>\</td\>

\<td\>Unit tests for \<code\>Asteroid\</code\>, \<code\>Score\</code\>, \<code\>Level\</code\> and \<code\>WordBank\</code\> pass.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Expected Results:\</strong\>\</td\>

\<td\>The target is locked on the first letter. The asteroid is removed when the word is finished, \<code\>Score.getAsteroidsDestroyed()\</code\> = 1 and the score goes up by that asteroid's points. Upper-case letters count as correct.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Category:\</strong\>\</td\>

\<td\>Integration test (white box)\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Requirement:\</strong\>\</td\>

\<td\>FR 3 (type to destroy asteroids), FR 80–82 (points by size)\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Automation:\</strong\>\</td\>

\<td\>Automated: \<code\>GameLoopTest.firstLetterLocksTarget\</code\>, \<code\>typingWordDestroysAsteroid\</code\>, \<code\>upperCaseCounts\</code\>\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Date Run:\</strong\>\</td\>

\<td\>2026-12-05\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Pass/Fail:\</strong\>\</td\>

\<td\>Pass\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Results:\</strong\>\</td\>

\<td\>\<code\>mvnw clean test\</code\> on the newest code: 277 of 277 tests passed.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Remarks:\</strong\>\</td\>

\<td\>Tester: Lance.\</td\>

\</tr\>

\</table\>

**#### IT-02**

\<table\>

\<tr\>

\<td\>\<strong\>Test Case Name:\</strong\>\</td\>

\<td\>\<strong\>IT-02: GameLoop ↔ Boss (a titan on every level)\</strong\>\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Case Description:\</strong\>\</td\>

\<td\>Checks the titan fight that ends every level from 1 to 5. Reaching the level's asteroid goal starts the fight instead of clearing the level. Typed asteroids fly at the \<code\>Boss\</code\> and take 1 HP per letter. The titan attacks the \<code\>Planet\</code\> every 10 s for 1 bar. Slow Time and Mega Blast leave asteroids that are already flying at the titan alone. Defeating the titan clears the level.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Steps:\</strong\>\</td\>

\<td\>1. Build each level 0–5 and check whether it has a titan.\<br\>2. Build level-5 loops on NORMAL, MEDIUM and HARDCORE and read the titan's health.\<br\>3. Destroy the goal number of asteroids and tick.\<br\>4. Type an asteroid and tick until it reaches the titan.\<br\>5. Tick 10 s without typing.\<br\>6. In the fight, use Slow Time, Grapeshot and Mega Blast.\<br\>7. Bring the titan to 0 HP. Also play a whole level 1 to the end.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Pre-Requisites:\</strong\>\</td\>

\<td\>\<code\>BossTest\</code\> and IT-01 pass.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Expected Results:\</strong\>\</td\>

\<td\>1: levels 1–5 have a titan, the tutorial does not. 2: health = \<code\>Boss.getStartingHealthFor(5, difficulty)\</code\> and Hardcore &gt; Easy. 3: \<code\>isBossFightActive()\</code\> is true and the state is still \<code\>PLAYING\</code\>; at least 3 asteroids are kept on screen. 4: titan HP drops by the word's length. 5: the shield drops by 1 just after 10 s. 6: thrown asteroids keep full speed and are not destroyed by Mega Blast; Grapeshot sends nearby asteroids at the titan. 7: \<code\>LEVEL_CLEARED\</code\>, \<code\>isBossDefeated()\</code\> is true; on level 1 the fight starts at exactly 10 destroyed asteroids.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Category:\</strong\>\</td\>

\<td\>Integration test (white box)\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Requirement:\</strong\>\</td\>

\<td\>FR 14, FR 119 (titan after the goal), FR 120, FR 123 (titan attacks), FR 124 (defeat clears the level)\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Automation:\</strong\>\</td\>

\<td\>Automated: \<code\>GameLoopTest.everyLevelHasATitanExceptTutorial\</code\>, \<code\>bossHealthByDifficulty\</code\>, \<code\>thresholdStartsBossFight\</code\>, \<code\>typedAsteroidDamagesBoss\</code\>, \<code\>bossAttacksPlanet\</code\>, \<code\>bossFightKeepsAsteroidsOnScreen\</code\>, \<code\>slowTimeWorksOnBossLevelBeforeFight\</code\>, \<code\>slowTimeWorksDuringBossFight\</code\>, \<code\>slowTimeSparesAsteroidsFlyingAtBoss\</code\>, \<code\>megaBlastSparesAsteroidsFlyingAtBoss\</code\>, \<code\>grapeshotRedirectsNearbyAsteroidsInBossFight\</code\>, \<code\>beatingBossClearsLevel\</code\>, \<code\>levelClearedAfterRequiredAsteroidsAndTitan\</code\>; \<code\>BossTest\</code\> (18 tests: titan names, WPM targets, health, attack timer)\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Date Run:\</strong\>\</td\>

\<td\>2026-12-05\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Pass/Fail:\</strong\>\</td\>

\<td\>Pass\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Results:\</strong\>\</td\>

\<td\>\<code\>mvnw clean test\</code\> on the newest code: 277 of 277 tests passed.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Remarks:\</strong\>\</td\>

\<td\>Tester: Lance.\</td\>

\</tr\>

\</table\>

**#### IT-03**

\<table\>

\<tr\>

\<td\>\<strong\>Test Case Name:\</strong\>\</td\>

\<td\>\<strong\>IT-03: LevelSaver → Progress, Statistics, HighScoreBoard, AccountManager\</strong\>\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Case Description:\</strong\>\</td\>

\<td\>Checks that one call to \<code\>LevelSaver.saveLevelResult(...)\</code\> updates all the parts it connects: lifetime \<code\>Statistics\</code\>, \<code\>Progress\</code\> (best score, unlock), the global \<code\>HighScoreBoard\</code\> and play time, each saved through \<code\>AccountManager\</code\> and \<code\>JsonDataRepository\</code\>. A score goes on the board only if it beats that player's best \<strong\>on the board\</strong\>, so a player whose scores were reset can get back on.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Steps:\</strong\>\</td\>

\<td\>1. Log in "pilot". Save a cleared level 1 with score 500.\<br\>2. Save a lost level 1 with score 300.\<br\>3. Save a cleared level 1 while \<code\>currentLevel\</code\> = 3.\<br\>4. Save a cleared level 5.\<br\>5. Save two scores and read the board.\<br\>6. A parent resets the high scores; save a score lower than the player's old best.\<br\>7. Reload everything from disk and compare.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Pre-Requisites:\</strong\>\</td\>

\<td\>\<code\>AccountManagerTest\</code\> and \<code\>HighScoreBoardTest\</code\> pass.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Expected Results:\</strong\>\</td\>

\<td\>1: \<code\>currentLevel\</code\> = 2, level 1 completed, best 500. 2: no unlock, best stays 500. 3: current level not moved back. 4: current level stays 5. 5: only a new best for that player is added. 6: the score appears on the reset board. 7: statistics show WPM, accuracy, errors, words and time.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Category:\</strong\>\</td\>

\<td\>Integration test (white box)\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Requirement:\</strong\>\</td\>

\<td\>FR 8, FR 76, FR 78, FR 83, FR 84, FR 102–108\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Automation:\</strong\>\</td\>

\<td\>Automated: \<code\>LevelSaverTest.clearingLevelUnlocksNextAndSaves\</code\>, \<code\>losingLevelDoesNotUnlock\</code\>, \<code\>replayingEarlierLevelKeepsCurrentLevel\</code\>, \<code\>lastLevelDoesNotGoPastMax\</code\>, \<code\>statisticsAreUpdated\</code\>, \<code\>onlyPersonalBestsGoOnHighScoreTable\</code\>, \<code\>scoreShowsAfterParentResetsHighScores\</code\>; \<code\>HighScoreBoardTest.bestScoreComesFromTheTable\</code\>\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Date Run:\</strong\>\</td\>

\<td\>2026-12-05\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Pass/Fail:\</strong\>\</td\>

\<td\>Pass\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Results:\</strong\>\</td\>

\<td\>\<code\>mvnw clean test\</code\> on the newest code: 277 of 277 tests passed.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Remarks:\</strong\>\</td\>

\<td\>Tester: Lance.\</td\>

\</tr\>

\</table\>

**### Manual integration test (UI layer)**

Start the game with \`mvnw.cmd javafx:run\` (or \`./mvnw javafx:run\`) from the project folder, then check the screen and the files in \`data/\`.

**#### IT-04**

\<table\>

\<tr\>

\<td\>\<strong\>Test Case Name:\</strong\>\</td\>

\<td\>\<strong\>IT-04: Parent / Teacher screens ↔ AccountManager parent actions\</strong\>\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Case Description:\</strong\>\</td\>

\<td\>Checks that the Parent / Teacher login calls \<code\>loginParent\</code\>, that the table is filled from \<code\>getAllAccounts()\</code\> (every account once a parent password exists), and that each button calls the matching back-end method and shows its result or error. Also checks that leaving the screen calls \<code\>logoutParent\</code\>.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Steps:\</strong\>\</td\>

\<td\>1. From the main menu click PARENT / TEACHER and enter \<code\>teach\</code\>.\<br\>2. Check the table columns and rows.\<br\>3. Click RESET PASSWORD with no row selected.\<br\>4. Select kid2 → RESET PASSWORD → \<code\>n3w!pa$s\</code\>.\<br\>5. Select kid2 → VIEW STATS &amp;amp; PROGRESS, then CLOSE.\<br\>6. RESET TYPING STATS → YES.\<br\>7. Select kid1 → SET PLAY TIME LIMIT → 30, WEEKLY; then 0.\<br\>8. Select kid2 → SET PLAY HOURS → 4 PM to 8 PM.\<br\>9. RESET HIGH SCORES → YES.\<br\>10. Press &amp;lt; BACK, then open PARENT / TEACHER again.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Pre-Requisites:\</strong\>\</td\>

\<td\>Parent password \<code\>teach\</code\>; kid1 without parental controls, kid2 and kid3 with them.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Expected Results:\</strong\>\</td\>

\<td\>Step 2: columns Username, Progress, Score, Time limit, Play hours; kid1, kid2 and kid3 are all listed. Step 3: "Select a player in the table first." Steps 4–9: the matching confirmation is shown ("Password reset (kid2).", "STATS · KID2" popup, "Statistics reset (kid2).", "30 min weekly", "Time limit removed (kid1).", "Play hours set to 4:00 PM to 8:00 PM (kid2).", "High scores reset."), the table updates and the JSON files change. Step 10: the password is asked for again.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Category:\</strong\>\</td\>

\<td\>Integration test (black box)\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Requirement:\</strong\>\</td\>

\<td\>Parental controls; play-time limits; play hours; resetting high scores\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Automation:\</strong\>\</td\>

\<td\>Manual\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Date Run:\</strong\>\</td\>

\<td\>2026-12-04\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Pass/Fail:\</strong\>\</td\>

\<td\>Pass\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Results:\</strong\>\</td\>

\<td\>Table columns: Username, Progress, Score, Time limit, Play hours; kid1, kid2 and kid3 all listed. No row: 'Select a player in the table first.'. Then 'Password reset (kid2).', the 'STATS · KID2' popup (lifetime stats, current level, levels cleared, difficulty, best scores) closed with CLOSE, 'Statistics reset (kid2).', '30 min weekly' then 'Time limit removed (kid1).', 'Play hours set to 4:00 PM to 8:00 PM (kid2).' and 'High scores reset.'. After &lt; BACK the password was asked for again. All 40 checks passed.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Remarks:\</strong\>\</td\>

\<td\>Tester: Lance.\</td\>

\</tr\>

\</table\>

**---**

**## 5. Validation Testing**

**### Approach**

Validation testing asks: does the finished game do what our requirements say? Each case takes one of the main requirements and checks it the way a user would, through the screen and without looking at the code. Inputs come from equivalence classes (valid or invalid passwords, locked or unlocked levels, parent or player), boundary values (5 vs 6 password characters, exactly 10 asteroids) and our use cases. When JUnit already checks the rule underneath, the test is listed under Automation, but the manual case still has to pass: only that shows the requirement works in the real game.

**\*\*Before every case:\*\*** start the game with \`mvnw.cmd javafx:run\`. Use a clean copy of the example \`data/\` folder, or move it aside when the case asks for an empty one (VT-01 and VT-02). Words are random, so type whatever is on screen.

**---**

**#### VT-01**

\<table\>

\<tr\>

\<td\>\<strong\>Test Case Name:\</strong\>\</td\>

\<td\>\<strong\>VT-01: Create an account (password rules)\</strong\>\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Case Description:\</strong\>\</td\>

\<td\>A new player can create an account. The password must have at least 6 characters, at least 1 number and at least 2 symbols. Invalid input is refused with a clear message.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Steps:\</strong\>\</td\>

\<td\>On the main menu click LOG IN, then CREATE ACCOUNT, and try, one at a time:\<br\>1. Username blank → CREATE\<br\>2. \<code\>kid1\</code\> / \<code\>ab1!@\</code\> (5 chars)\<br\>3. \<code\>kid1\</code\> / \<code\>abcd!@\</code\> (no number)\<br\>4. \<code\>kid1\</code\> / \<code\>abcd1!\</code\> (1 symbol)\<br\>5. \<code\>kid1\</code\> / \<code\>ab 1!x\</code\> (a space is not a symbol)\<br\>6. \<code\>kid1\</code\> / \<code\>abc1!@\</code\> with confirm \<code\>abc1!#\</code\>\<br\>7. \<code\>kid1\</code\> / \<code\>typ!ng#1\</code\> with confirm \<code\>typ!ng#1\</code\>\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Pre-Requisites:\</strong\>\</td\>

\<td\>Empty \<code\>data/\</code\> folder (so no parental password exists yet).\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Expected Results:\</strong\>\</td\>

\<td\>1: "Pick a username." 2–5: the password rule text is shown in red. 6: "Passwords don't match." 7: the popup closes, the username box is filled with \<code\>kid1\</code\>, and "Account created. Log in to play!" is shown.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Category:\</strong\>\</td\>

\<td\>Validation test (black box: equivalence classes and boundary values)\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Requirement:\</strong\>\</td\>

\<td\>Account creation; password rules\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Automation:\</strong\>\</td\>

\<td\>Manual (rule also checked by \<code\>AccountManagerTest.passwordRulesEnforced\</code\>)\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Date Run:\</strong\>\</td\>

\<td\>2026-12-04\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Pass/Fail:\</strong\>\</td\>

\<td\>Pass\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Results:\</strong\>\</td\>

\<td\>Blank username: 'Pick a username.'. Each password that breaks the rule showed the rule. Mismatched confirm: 'Passwords don't match.'. A valid password closed the popup, filled in the username and showed 'Account created. Log in to play!'.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Remarks:\</strong\>\</td\>

\<td\>Tester: Lance. The valid password used was \<code\>typ!ng#1\</code\>.\</td\>

\</tr\>

\</table\>

**#### VT-02**

\<table\>

\<tr\>

\<td\>\<strong\>Test Case Name:\</strong\>\</td\>

\<td\>\<strong\>VT-02: Clear a level and unlock the next one\</strong\>\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Case Description:\</strong\>\</td\>

\<td\>A level is cleared by destroying its goal number of asteroids (10, 15, 20, 25, 30 for levels 1–5) and then beating that planet's titan. Clearing a level unlocks the next one.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Steps:\</strong\>\</td\>

\<td\>1. Start level 1 and destroy asteroids. Watch "ASTEROIDS n/10".\<br\>2. At 10/10 check that the titan fight starts instead of the level ending.\<br\>3. Beat the titan.\<br\>4. Click NEXT LEVEL.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Pre-Requisites:\</strong\>\</td\>

\<td\>A new player.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Expected Results:\</strong\>\</td\>

\<td\>2: "MOON TITAN ATTACKS!" and the HUD changes to "BOSS HP". 3: the "LEVEL COMPLETE" dialog appears with a summary, NEXT LEVEL, REPLAY and LEVEL SELECT. 4: "LEVEL 2 · MARS" starts with "ASTEROIDS 0/15".\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Category:\</strong\>\</td\>

\<td\>Validation test (black box: boundary 9 / 10)\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Requirement:\</strong\>\</td\>

\<td\>FR 8; FR 119\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Automation:\</strong\>\</td\>

\<td\>Manual (\<code\>GameLoopTest.levelClearedAfterRequiredAsteroids\</code\>, \<code\>LevelSaverTest.clearingLevelUnlocksNextAndSaves\</code\>)\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Date Run:\</strong\>\</td\>

\<td\>2026-12-04\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Pass/Fail:\</strong\>\</td\>

\<td\>Pass\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Results:\</strong\>\</td\>

\<td\>At 10/10 the level did not end: 'MOON TITAN ATTACKS!' and the HUD changed to 'BOSS HP 75/75'. Beating the titan: 'LEVEL COMPLETE' (Score 248, Asteroids 31, WPM 48, Accuracy 100%) with NEXT LEVEL and REPLAY. Level 2 started with 'ASTEROIDS 0/15'.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Remarks:\</strong\>\</td\>

\<td\>Tester: Lance.\</td\>

\</tr\>

\</table\>

**#### VT-03**

\<table\>

\<tr\>

\<td\>\<strong\>Test Case Name:\</strong\>\</td\>

\<td\>\<strong\>VT-03: Parent manages players (view stats, reset password, statistics, high scores)\</strong\>\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Case Description:\</strong\>\</td\>

\<td\>In parent mode the parent sees every account on the computer and can view a player's statistics and progress, reset their password (password rules still apply), reset their typing statistics (this also clears their best scores, but keeps level progress), and reset the global high scores.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Steps:\</strong\>\</td\>

\<td\>1. Open PARENT / TEACHER and check the table.\<br\>2. Select kid2 → VIEW STATS &amp;amp; PROGRESS → CLOSE.\<br\>3. Select kid2 → RESET PASSWORD → \<code\>weak\</code\>, then \<code\>n3w!pa$s\</code\>.\<br\>4. RESET TYPING STATS → YES.\<br\>5. RESET HIGH SCORES → YES.\<br\>6. Log in as kid2 with the old password, then with the new one.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Pre-Requisites:\</strong\>\</td\>

\<td\>Parental password \<code\>teach\</code\> set. kid1 (no parental box), kid2 and kid3 (parental box) exist.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Expected Results:\</strong\>\</td\>

\<td\>1: kid1, kid2 and kid3 are listed. 2: "STATS · KID2" with Lifetime typing stats, Current level, Levels cleared, Difficulty and Best scores; CLOSE returns to the table. 3: "That password doesn't follow the rule.", then "Password reset (kid2)." 4: "Statistics reset (kid2)." 5: "High scores reset." 6: the old password fails, the new one works, and kid2's LIFETIME statistics are zero.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Category:\</strong\>\</td\>

\<td\>Validation test (black box)\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Requirement:\</strong\>\</td\>

\<td\>Parental controls (3.1.12); resetting high scores\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Automation:\</strong\>\</td\>

\<td\>Manual (\<code\>AccountManagerTest.parentCanResetPassword\</code\>, \<code\>parentSeesOnlyControlledAccounts\</code\>, \<code\>parentCanResetGlobalHighScores\</code\>)\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Date Run:\</strong\>\</td\>

\<td\>2026-12-04\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Pass/Fail:\</strong\>\</td\>

\<td\>Pass\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Results:\</strong\>\</td\>

\<td\>kid1, kid2 and kid3 were listed. 'STATS · KID2' showed lifetime stats, current level, levels cleared, difficulty and best scores; CLOSE went back. \<code\>weak\</code\>: 'That password doesn't follow the rule.'; then 'Password reset (kid2).'. 'Statistics reset (kid2).'. 'High scores reset.', and HIGH SCORES then showed 'No scores on Moon yet. Be the first!'. kid2's old password gave 'Incorrect username or password' and the new one opened 'PLAYER · KID2'.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Remarks:\</strong\>\</td\>

\<td\>Tester: Lance.\</td\>

\</tr\>

\</table\>

**#### VT-04**

\<table\>

\<tr\>

\<td\>\<strong\>Test Case Name:\</strong\>\</td\>

\<td\>\<strong\>VT-04: Change your own password\</strong\>\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Case Description:\</strong\>\</td\>

\<td\>A logged-in player can change their password from STATS &amp; SETTINGS. They need their current password, and the new one must follow the password rule. A player with parental controls also needs the parent password, and typing it does not unlock parent mode.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Steps:\</strong\>\</td\>

\<td\>1. Log in as \<code\>kid2\</code\> (no parental controls). STATS &amp; SETTINGS → CHANGE PASSWORD.\<br\>2. Wrong current password → SAVE.\<br\>3. Right current password, new password \<code\>weak\</code\> → SAVE.\<br\>4. New \<code\>n3w!pa$s\</code\>, confirm \<code\>n3w!pa$t\</code\> → SAVE.\<br\>5. Confirm \<code\>n3w!pa$s\</code\> → SAVE.\<br\>6. Log out. Log in with the old password, then the new one.\<br\>7. Log in as \<code\>kid1\</code\> (parental controls) and open CHANGE PASSWORD. Enter a valid new password with parent password \<code\>nope\</code\>, then \<code\>teach\</code\>.\<br\>8. Open PARENT / TEACHER MENU.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Pre-Requisites:\</strong\>\</td\>

\<td\>Example \<code\>data/\</code\> folder (kid1, kid2, parent password \<code\>teach\</code\>).\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Expected Results:\</strong\>\</td\>

\<td\>1: no parent password field for kid2. 2: "Your current password is wrong." 3: the password rule. 4: "New passwords don't match." 5: "PASSWORD CHANGED". 6: the old password fails, the new one works. 7: "Parent password (required)" is shown; \<code\>nope\</code\> gives "Wrong parent password. Your account has parental controls, so a parent must agree.", \<code\>teach\</code\> changes it. 8: the parent password is still asked for.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Category:\</strong\>\</td\>

\<td\>Validation test (black box: equivalence classes)\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Requirement:\</strong\>\</td\>

\<td\>Account management; parental controls\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Automation:\</strong\>\</td\>

\<td\>Manual (AccountManagerTest.changeOwnPasswordReportsEachProblem, controlledPlayerChangesOwnPasswordWithParentPassword, uncontrolledPlayerChangesOwnPasswordWithoutParent)\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Date Run:\</strong\>\</td\>

\<td\>2026-12-05\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Pass/Fail:\</strong\>\</td\>

\<td\>Pass\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Results:\</strong\>\</td\>

\<td\>Every step gave the expected message. kid2's old password was refused and \<code\>n3w!pa$s\</code\> logged in. kid1 needed the parent password: \<code\>nope\</code\> was refused, \<code\>teach\</code\> worked, and PARENT / TEACHER MENU still asked for the password afterwards. Both \<code\>credentials.json\</code\> files held the new passwords. 15 of 15 checks passed.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Remarks:\</strong\>\</td\>

\<td\>Tester: Lance. New in the 2026-12-05 code.\</td\>

\</tr\>

\</table\>

**#### VT-05**

\<table\>

\<tr\>

\<td\>\<strong\>Test Case Name:\</strong\>\</td\>

\<td\>\<strong\>VT-05: Example save data loads\</strong\>\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Case Description:\</strong\>\</td\>

\<td\>The submission includes an example \<code\>data/\</code\> folder: a parent password and two players with saved progress, statistics and high scores. The game should load all of it without any setup.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Steps:\</strong\>\</td\>

\<td\>1. Start the game with the example \<code\>data/\</code\> folder in the project folder.\<br\>2. Open HIGH SCORES.\<br\>3. Open PARENT / TEACHER with \<code\>teach\</code\>.\<br\>4. Log in as \<code\>kid1\</code\> / \<code\>typ!ng#1\</code\>. Check the player screen, STATS &amp; SETTINGS → LIFETIME and SELECT LEVEL, then start a level.\<br\>5. Log in as \<code\>kid2\</code\> / \<code\>typ!ng#2\</code\> and check the same screens.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Pre-Requisites:\</strong\>\</td\>

\<td\>A clean copy of the example \<code\>data/\</code\> folder.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Expected Results:\</strong\>\</td\>

\<td\>2: level 1 lists kid2 330 and kid1 248. 3: kid1 "Level 4 of 5", 2,393, "60 min daily"; kid2 "Level 2 of 5", 330, "none". 4: kid1 has 2,393 points, levels 1–3 CLEARED and Neptune UNLOCKED, and LIFETIME shows Best WPM 31, Accuracy 94%, Errors 38, Words typed 152, Time played 0h 21m, Bosses defeated 3. 5: kid2 has 330 points, Moon CLEARED and Mars UNLOCKED.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Category:\</strong\>\</td\>

\<td\>Validation test (black box)\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Requirement:\</strong\>\</td\>

\<td\>Data: example save state and statistics (1.2 Data)\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Automation:\</strong\>\</td\>

\<td\>Manual\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Date Run:\</strong\>\</td\>

\<td\>2026-12-05\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Pass/Fail:\</strong\>\</td\>

\<td\>Pass\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Results:\</strong\>\</td\>

\<td\>Every value above matched. Level 1 started normally for kid1.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Remarks:\</strong\>\</td\>

\<td\>Tester: Lance.\</td\>

\</tr\>

\</table\>

**---**

**## 6. System Testing**

**### Approach**

System testing checks the game as a whole on the machines it will run on: Java 25 and JavaFX 25, the Maven wrapper, the file system where \`data/\` lives, the display and its scaling, and the keyboard. The tester only uses the built game and the README. The focus is Windows support (building and running the tests there) and saving correctly when the game exits.

**\*\*Platforms:\*\***

| ID | Machine | OS | Java | Used in |

|---|---|---|---|---|

| P1 | Team laptop | Windows 10 or 11 (64-bit) | JDK 25 | ST-01, ST-02 |

| P2 | Test PC | Ubuntu 24.04 | OpenJDK 25.0.5 | ST-02 (run so far) |

**---**

**#### ST-01**

\<table\>

\<tr\>

\<td\>\<strong\>Test Case Name:\</strong\>\</td\>

\<td\>\<strong\>ST-01: Build and run the JUnit suite on Windows\</strong\>\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Case Description:\</strong\>\</td\>

\<td\>Checks that the project builds and that every automated test passes on Windows using only the Maven wrapper included in the repository (no separate Maven install).\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Steps:\</strong\>\</td\>

\<td\>1. On P1, clone the repository from GitLab.\<br\>2. Open Command Prompt in the project folder.\<br\>3. Run \<code\>mvnw.cmd clean test\</code\>.\<br\>4. Repeat on P2.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Pre-Requisites:\</strong\>\</td\>

\<td\>JDK 25 installed and \<code\>JAVA_HOME\</code\> set. Internet access for the first Maven download.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Expected Results:\</strong\>\</td\>

\<td\>\<code\>BUILD SUCCESS\</code\>, with "Tests run: 277, Failures: 0, Errors: 0, Skipped: 0". No test leaves files in the project's \<code\>data/\</code\> folder.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Category:\</strong\>\</td\>

\<td\>System test (black box, platform)\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Requirement:\</strong\>\</td\>

\<td\>Runs on Windows; build from the repository\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Automation:\</strong\>\</td\>

\<td\>Automated suite, started by hand\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Date Run:\</strong\>\</td\>

\<td\>Not run yet\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Pass/Fail:\</strong\>\</td\>

\<td\>Not run\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Results:\</strong\>\</td\>

\<td\>Scheduled on the team's Windows laptop (P1) before the final submission.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Remarks:\</strong\>\</td\>

\<td\>The same command (\<code\>./mvnw clean test\</code\>) passed on Linux with OpenJDK 25.0.5 on 2026-12-05: 277 tests, 0 failures, BUILD SUCCESS, and no files left in the project's \<code\>data/\</code\> folder.\</td\>

\</tr\>

\</table\>

**#### ST-02**

\<table\>

\<tr\>

\<td\>\<strong\>Test Case Name:\</strong\>\</td\>

\<td\>\<strong\>ST-02: Exit dialogs\</strong\>\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Case Description:\</strong\>\</td\>

\<td\>Both EXIT buttons ask "ARE YOU SURE?" before closing. On the player screen the question is "Do you want to exit the game?" and YES saves once more, then closes. On the main menu it is "Exit Meteor Strike?". NO or Esc keeps the game open.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Steps:\</strong\>\</td\>

\<td\>1. Player screen: EXIT → NO, then EXIT → Esc.\<br\>2. Change a setting, then EXIT → YES. Restart and check the setting.\<br\>3. Main menu (nobody logged in): EXIT → NO, then EXIT → YES.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Pre-Requisites:\</strong\>\</td\>

\<td\>Logged in as \<code\>kid2\</code\> (example data).\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Expected Results:\</strong\>\</td\>

\<td\>1: the dialog closes and the player screen stays. 2: the game closes and the setting is kept. 3: "Exit Meteor Strike?"; NO keeps the menu, YES closes the game.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Category:\</strong\>\</td\>

\<td\>System test (black box)\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Requirement:\</strong\>\</td\>

\<td\>Saving; exiting the game\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Automation:\</strong\>\</td\>

\<td\>Manual\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Date Run:\</strong\>\</td\>

\<td\>2026-12-05\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Pass/Fail:\</strong\>\</td\>

\<td\>Pass (Linux)\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Test Results:\</strong\>\</td\>

\<td\>Player screen: 'ARE YOU SURE?' / 'Do you want to exit the game?'. NO and Esc both closed it and START NEW GAME was still there. After choosing HARDCORE, YES closed the game and \<code\>progress.json\</code\> held \<code\>"difficulty": "HARDCORE"\</code\>. Main menu: 'Exit Meteor Strike?'; NO kept the menu, YES closed the game.\</td\>

\</tr\>

\<tr\>

\<td\>\<strong\>Remarks:\</strong\>\</td\>

\<td\>Tester: Lance. The setting was checked in the file, not by restarting. Still to run on Windows.\</td\>

\</tr\>

\</table\>

**---**

**## 7. Traceability (requirement → test cases)**

| Requirement area | Unit (JUnit class) | Integration | Validation | System |

|---|---|---|---|---|

| Account creation and password rules | AccountManagerTest, CredentialsTest | IT-04 | VT-01 | ST-01 |

| Change your own password | AccountManagerTest | | VT-04 | ST-01 |

| Typing, targeting and scoring (FR 3, FR 12, FR 80–82) | GameLoopTest, ScoreTest, AsteroidScoringTest | IT-01 | VT-02 | ST-01 |

| Level clear, unlocking, autosave (FR 8, FR 76–78) | LevelTest, ProgressTest, LevelSaverTest | IT-03 | VT-02 | ST-02 |

| Titan fights (FR 14, FR 119–125) | BossTest, GameLoopTest | IT-02 | VT-02 | ST-01 |

| High scores and statistics (FR 83–84, FR 102–108) | HighScoreBoardTest, StatisticsTest, LevelSaverTest | IT-03 | VT-03 | ST-01 |

| Parent / teacher mode (3.1.12) | GlobalSettingsTest, AccountManagerTest, PlayWindowTest | IT-04 | VT-03 | ST-01 |

| Saving and exiting | JsonDataRepositoryTest, LevelSaverTest | IT-03 | VT-05 | ST-02 |

| Example save data (1.2 Data) | none | | VT-05 | ST-02 |

| Runs on Windows | none | | | ST-01 |

The other rules (power-ups, difficulty, play-time limits and hours, word bank, Windows-safe usernames, damaged files) are covered by the unit tests in section 3; the test classes table says which class checks what.

**---**

**## 8. Why this plan is enough**

\* **\*\*Every class is tested at the right level.\*\*** All 20 back-end classes with behaviour, plus \`Credits\`, have JUnit tests (277 tests in 21 classes). The JavaFX classes are covered by the manual cases.

\* **\*\*Every layer is joined and tested.\*\*** The integration cases go bottom-up: the model into \`GameLoop\` (IT-01, IT-02), the data classes through \`AccountManager\` and \`LevelSaver\` to disk (IT-03), and the back end up to the screens (IT-04).

\* **\*\*The main requirements are checked in the real game.\*\*** Each validation case has a clear pass/fail check, and section 7 shows which tests cover which requirement.

\* **\*\*Both kinds of bug are targeted.\*\*** White-box tests find logic mistakes (wrong branch, off-by-one, missing check). Black-box tests find missing or misunderstood requirements and problems you only see on screen.

\* **\*\*Windows is tested directly\*\*** (ST-01): the build and the full JUnit suite on the target platform.

**---**

**## 9. Where we are (2026-12-05)**

| Level | Cases | Run | Passed | Not run |

|---|---|---|---|---|

| Unit (JUnit tests) | 277 | 277 | 277 | 0 |

| Integration | 4 | 4 | 4 | 0 |

| Validation | 5 | 5 | 5 | 0 |

| System | 2 | 1 | 1 (Linux) | 1 (ST-01, needs Windows) |

\* All 277 JUnit tests pass on the newest code.

\* Every manual case that has been run passed. They were run on Linux (see 2.3).

\* **\*\*Next:\*\*** ST-01 on Windows (P1) before the final submission, and ST-02 repeated there.