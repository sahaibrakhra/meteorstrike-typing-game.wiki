**# 1.3 Test Plan — Meteor Strike**

Group 1's test plan for Meteor Strike, a JavaFX typing game.

| Level | Covers | Technique | Run |

|---|---|---|---|

| Unit | Each back-end class alone | White box + black box | 277 JUnit tests |

| Integration | Classes joined bottom-up | Mostly white box | 3 JUnit + 1 manual |

| Validation | Main requirements in the game | Black box | Manual |

| System | Whole game on real machines | Black box | Manual |

**---**

**## 1. Scope**

We test everything a player, parent or teacher can reach from the screen.

\* **\*\*In scope:\*\*** accounts, gameplay, levels, titans, power-ups, saving, high scores, statistics, parent mode, example data.

\* **\*\*Not tested in the GUI:\*\*** \`changeUsername\`, music, sound effects, \`highestLevel\`, \`levelPeakWpm\`. No screen uses them. Unit tests cover them.

\* **\*\*Out of scope:\*\*** pixel-level art checks, automated GUI tests, \`data/\` folder security.

**---**

**## 2. Approach**

\* **\*\*White box:\*\*** cases come from the code. We test every branch and boundary.

\* **\*\*Black box:\*\*** cases come from the requirements. We use equivalence classes, boundary values and use cases.

\* **\*\*Order:\*\*** unit, integration (bottom-up), validation, system.

\* **\*\*Environment:\*\*** Java 25, JavaFX 25, Gson 2.13.2, JUnit 5.13.4, Maven wrapper. Target: Windows 10/11.

\* **\*\*Test data:\*\*** JUnit uses temporary folders. Manual tests use the example \`data/\` folder (kid1, kid2, parent password \`teach\`).

\* **\*\*Manual runs so far:\*\*** Linux, Ubuntu 24.04, OpenJDK 25.0.5. A script sent the keys and read the screen. No game code was changed.

\* **\*\*Exit criteria:\*\*** all JUnit tests pass, every case passes, at least one Windows system test passes.

**---**

**## 3. Unit Testing**

**### Approach**

We unit test every class in \`meteorstrike.logic\`. It holds all the game rules. It has no JavaFX code, so tests run fast without a window. \`Credits\` is also tested. The JavaFX screens are tested by hand.

We use JUnit 5 with Maven Surefire. \`@TempDir\` keeps save tests away from real data. A seeded \`Random\` and fixed word files make results repeatable. Dates and times are passed in, not read from the clock.

White-box tests cover every branch. Examples: lose before win, each typing path, each free Mega Blast rule.

Boundary tests: shield 1 → 0, 3 power-up charges, 10 vs 11 high scores, 5 vs 6 password characters, day 1 vs day 7 of a time limit.

Black-box tests use one value per class: good and bad passwords, safe and unsafe usernames, parent and player. Corrupt files must not crash the game.

**### How to run**

\`\`\`bash

./mvnw test

\`\`\`

\`\`\`bash

mvnw.cmd test

\`\`\`

**### Test classes**

| Test class | Tests | Checks |

|---|---|---|

| \`GameLoopTest\` | 55 | Spawning, typing, damage, win and lose, pause, power-ups, titans, tutorial |

| \`AccountManagerTest\` | 34 | Accounts, login, passwords, parent actions, time limits |

| \`JsonDataRepositoryTest\` | 20 | Saving, loading, bad usernames, corrupt files |

| \`BossTest\` | 18 | Titan names, health, attacks |

| \`LevelTest\` | 17 | Level and difficulty settings |

| \`PlanetTest\` | 15 | Shield damage |

| \`PowerUpInventoryTest\` | 15 | Collecting and using power-ups |

| \`WordBankTest\` | 15 | Word list, tiers, no repeats |

| \`ScoreTest\` | 11 | Points, penalty, WPM, accuracy |

| \`CredentialsTest\` | 11 | Password check, time limits |

| \`LevelSaverTest\` | 11 | Saving a finished level |

| \`PlayWindowTest\` | 10 | Allowed play hours |

| \`HighScoreBoardTest\` | 10 | Top ten table |

| \`ProgressTest\` | 7 | Unlocking, best scores |

| \`StatisticsTest\` | 7 | WPM, accuracy, counters |

| \`CreditsTest\` | 6 | Credits text |

| \`GlobalSettingsTest\` | 5 | Parent password |

| \`AsteroidTest\` | 4 | Movement, typing |

| \`AsteroidScoringTest\` | 4 | Size by word length, multipliers |

| \`HighScoreEntryTest\` | 1 | Entry values |

| \`AccountTest\` | 1 | Account parts |

| **\*\*Total\*\*** | **\*\*277\*\*** | |

**### Latest run**

| Date | Result |

|---|---|

| 2026-12-05 | 277 of 277 passed (Linux, OpenJDK 25.0.5) |

**---**

**## 4. Integration Testing**

**### Strategy**

We integrate bottom-up. The model classes were built and tested first.

\`\`\`

Layer 4  JavaFX screens       (manual: IT-04)

Layer 3  GameData bridge

Layer 2  GameLoop, AccountManager → LevelSaver   (JUnit drivers: IT-01 to IT-03)

Layer 1  Model and save classes

\`\`\`

\* **\*\*IT-01, IT-02:\*\*** \`GameLoopTest\` is the driver. It calls \`tick()\` and \`handleKey()\` like the screen does.

\* **\*\*IT-03:\*\*** \`LevelSaverTest\` is the driver. It writes real files to a temporary folder.

\* **\*\*IT-04:\*\*** the tester is the driver. They use the real screens.

\* No stubs are needed. Every lower layer is real and already tested.

**### IT-01**

| **\*\*Test Case Name:\*\*** | **\*\*IT-01: Typing → GameLoop → Asteroid → Score\*\*** |

|---|---|

| **\*\*Test Case Description:\*\*** | Typing a word destroys its asteroid and adds points. |

| **\*\*Test Steps:\*\*** | 1. Build a level 1 \`GameLoop\` with a seeded \`Random\`.\<br\>2. Tick until an asteroid spawns.\<br\>3. Type its first letter.\<br\>4. Type the rest.\<br\>5. Type a word in upper case. |

| **\*\*Pre-Requisites:\*\*** | Unit tests pass. |

| **\*\*Expected Results:\*\*** | 3: the asteroid is targeted. 4: it is destroyed and points are added. 5: upper case works. |

| **\*\*Test Category:\*\*** | Integration (white box) |

| **\*\*Requirement:\*\*** | FR 3, FR 80–82 |

| **\*\*Automation:\*\*** | \`GameLoopTest.firstLetterLocksTarget\`, \`typingWordDestroysAsteroid\`, \`upperCaseCounts\` |

| **\*\*Date Run:\*\*** | 2026-12-05 |

| **\*\*Pass/Fail:\*\*** | Pass |

| **\*\*Test Results:\*\*** | All passed (277 of 277). |

| **\*\*Remarks:\*\*** | Tester: Lance. |

**### IT-02**

| **\*\*Test Case Name:\*\*** | **\*\*IT-02: GameLoop ↔ Boss\*\*** |

|---|---|

| **\*\*Test Case Description:\*\*** | Every level ends with a titan fight. |

| **\*\*Test Steps:\*\*** | 1. Check levels 0–5 for a titan.\<br\>2. Read titan health per difficulty.\<br\>3. Reach the asteroid goal.\<br\>4. Type an asteroid at the titan.\<br\>5. Wait 10 s.\<br\>6. Bring the titan to 0 HP. |

| **\*\*Pre-Requisites:\*\*** | \`BossTest\` and IT-01 pass. |

| **\*\*Expected Results:\*\*** | 1: levels 1–5 have a titan. 2: Hardcore has more health than Easy. 3: the fight starts. 4: titan HP drops by the word length. 5: the shield loses 1 bar. 6: the level is cleared. |

| **\*\*Test Category:\*\*** | Integration (white box) |

| **\*\*Requirement:\*\*** | FR 14, FR 119–124 |

| **\*\*Automation:\*\*** | \`GameLoopTest.everyLevelHasATitanExceptTutorial\`, \`bossHealthByDifficulty\`, \`thresholdStartsBossFight\`, \`typedAsteroidDamagesBoss\`, \`bossAttacksPlanet\`, \`beatingBossClearsLevel\` |

| **\*\*Date Run:\*\*** | 2026-12-05 |

| **\*\*Pass/Fail:\*\*** | Pass |

| **\*\*Test Results:\*\*** | All passed (277 of 277). |

| **\*\*Remarks:\*\*** | Tester: Lance. |

**### IT-03**

| **\*\*Test Case Name:\*\*** | **\*\*IT-03: LevelSaver → Progress, Statistics, High Scores\*\*** |

|---|---|

| **\*\*Test Case Description:\*\*** | One save updates progress, statistics and high scores on disk. |

| **\*\*Test Steps:\*\*** | 1. Save a cleared level 1.\<br\>2. Save a lost level 1.\<br\>3. Save two scores.\<br\>4. Reload from disk. |

| **\*\*Pre-Requisites:\*\*** | \`AccountManagerTest\` and \`HighScoreBoardTest\` pass. |

| **\*\*Expected Results:\*\*** | 1: level 2 unlocks. 2: nothing unlocks. 3: only a new best is added. 4: all values match. |

| **\*\*Test Category:\*\*** | Integration (white box) |

| **\*\*Requirement:\*\*** | FR 8, FR 76–78, FR 83–84, FR 102–108 |

| **\*\*Automation:\*\*** | \`LevelSaverTest.clearingLevelUnlocksNextAndSaves\`, \`losingLevelDoesNotUnlock\`, \`onlyPersonalBestsGoOnHighScoreTable\`, \`statisticsAreUpdated\` |

| **\*\*Date Run:\*\*** | 2026-12-05 |

| **\*\*Pass/Fail:\*\*** | Pass |

| **\*\*Test Results:\*\*** | All passed (277 of 277). |

| **\*\*Remarks:\*\*** | Tester: Lance. |

**### IT-04**

| **\*\*Test Case Name:\*\*** | **\*\*IT-04: Parent screens ↔ AccountManager\*\*** |

|---|---|

| **\*\*Test Case Description:\*\*** | Each parent button calls the back end and shows the result. |

| **\*\*Test Steps:\*\*** | 1. PARENT / TEACHER → enter \`teach\`.\<br\>2. Click RESET PASSWORD with no row selected.\<br\>3. Reset kid2's password.\<br\>4. View kid2's stats.\<br\>5. Set kid1 a 30 min weekly limit.\<br\>6. Set kid2's play hours to 4–8 PM.\<br\>7. Reset high scores.\<br\>8. Click \< BACK and reopen. |

| **\*\*Pre-Requisites:\*\*** | Parent password \`teach\`. kid1, kid2, kid3 exist. |

| **\*\*Expected Results:\*\*** | 1: all accounts are listed. 2: "Select a player in the table first." 3–7: a confirmation shows and the table updates. 8: the password is asked again. |

| **\*\*Test Category:\*\*** | Integration (black box) |

| **\*\*Requirement:\*\*** | Parental controls |

| **\*\*Automation:\*\*** | Manual |

| **\*\*Date Run:\*\*** | 2026-12-04 |

| **\*\*Pass/Fail:\*\*** | Pass |

| **\*\*Test Results:\*\*** | Every step showed the expected message. 40 of 40 checks passed. |

| **\*\*Remarks:\*\*** | Tester: Lance. |

**---**

**## 5. Validation Testing**

**### Approach**

Each case checks one requirement in the real game. We use the screen only, not the code. Start the game with \`mvnw.cmd javafx:run\`.

**### VT-01**

| **\*\*Test Case Name:\*\*** | **\*\*VT-01: Create an account\*\*** |

|---|---|

| **\*\*Test Case Description:\*\*** | Passwords need 6+ characters, 1 number and 2 symbols. |

| **\*\*Test Steps:\*\*** | LOG IN → CREATE ACCOUNT, then try:\<br\>1. Blank username.\<br\>2. \`ab1!@\` (5 characters).\<br\>3. \`abcd!@\` (no number).\<br\>4. \`abcd1!\` (1 symbol).\<br\>5. Passwords that don't match.\<br\>6. \`kid1\` / \`typ!ng#1\`. |

| **\*\*Pre-Requisites:\*\*** | No \`data/\` folder. |

| **\*\*Expected Results:\*\*** | 1: "Pick a username." 2–4: the password rule shows. 5: "Passwords don't match." 6: "Account created. Log in to play!" |

| **\*\*Test Category:\*\*** | Validation (black box, boundary values) |

| **\*\*Requirement:\*\*** | Account creation |

| **\*\*Automation:\*\*** | Manual (\`AccountManagerTest.passwordRulesEnforced\`) |

| **\*\*Date Run:\*\*** | 2026-12-04 |

| **\*\*Pass/Fail:\*\*** | Pass |

| **\*\*Test Results:\*\*** | Every step showed the expected message. |

| **\*\*Remarks:\*\*** | Tester: Lance. |

**### VT-02**

| **\*\*Test Case Name:\*\*** | **\*\*VT-02: Clear a level\*\*** |

|---|---|

| **\*\*Test Case Description:\*\*** | Reach the asteroid goal, beat the titan, unlock the next level. |

| **\*\*Test Steps:\*\*** | 1. Play level 1 to 10/10 asteroids.\<br\>2. Beat the titan.\<br\>3. Click NEXT LEVEL. |

| **\*\*Pre-Requisites:\*\*** | A new player. |

| **\*\*Expected Results:\*\*** | 1: "MOON TITAN ATTACKS!" 2: "LEVEL COMPLETE". 3: Level 2 starts. |

| **\*\*Test Category:\*\*** | Validation (black box, boundary 9/10) |

| **\*\*Requirement:\*\*** | FR 8, FR 119 |

| **\*\*Automation:\*\*** | Manual (\`GameLoopTest.levelClearedAfterRequiredAsteroidsAndTitan\`) |

| **\*\*Date Run:\*\*** | 2026-12-04 |

| **\*\*Pass/Fail:\*\*** | Pass |

| **\*\*Test Results:\*\*** | Titan appeared at 10/10. Level complete with score 248. Level 2 started. |

| **\*\*Remarks:\*\*** | Tester: Lance. |

**### VT-03**

| **\*\*Test Case Name:\*\*** | **\*\*VT-03: Parent manages players\*\*** |

|---|---|

| **\*\*Test Case Description:\*\*** | A parent can view stats, reset a password, reset stats and reset high scores. |

| **\*\*Test Steps:\*\*** | 1. Open PARENT / TEACHER.\<br\>2. View kid2's stats.\<br\>3. Reset kid2's password to \`weak\`, then \`n3w!pa$s\`.\<br\>4. Reset typing stats.\<br\>5. Reset high scores.\<br\>6. Log in as kid2 with the old and new password. |

| **\*\*Pre-Requisites:\*\*** | Parent password \`teach\`. kid1, kid2, kid3 exist. |

| **\*\*Expected Results:\*\*** | 1: all accounts are listed. 2: the stats popup shows. 3: \`weak\` is refused, then "Password reset (kid2)." 4–5: a confirmation shows. 6: only the new password works. |

| **\*\*Test Category:\*\*** | Validation (black box) |

| **\*\*Requirement:\*\*** | Parental controls (3.1.12) |

| **\*\*Automation:\*\*** | Manual (\`AccountManagerTest.parentCanResetPassword\`, \`parentSeesEveryAccount\`, \`parentCanResetGlobalHighScores\`) |

| **\*\*Date Run:\*\*** | 2026-12-04 |

| **\*\*Pass/Fail:\*\*** | Pass |

| **\*\*Test Results:\*\*** | Every step showed the expected result. |

| **\*\*Remarks:\*\*** | Tester: Lance. |

**### VT-04**

| **\*\*Test Case Name:\*\*** | **\*\*VT-04: Change your own password\*\*** |

|---|---|

| **\*\*Test Case Description:\*\*** | A player can change their password. Players with parental controls also need the parent password. |

| **\*\*Test Steps:\*\*** | 1. Log in as kid2. STATS & SETTINGS → CHANGE PASSWORD.\<br\>2. Wrong current password.\<br\>3. New password \`weak\`.\<br\>4. New passwords that don't match.\<br\>5. A valid new password.\<br\>6. Log in with the old, then the new password.\<br\>7. As kid1, try parent password \`nope\`, then \`teach\`. |

| **\*\*Pre-Requisites:\*\*** | Example \`data/\` folder. |

| **\*\*Expected Results:\*\*** | 2: "Your current password is wrong." 3: the password rule shows. 4: "New passwords don't match." 5: "PASSWORD CHANGED". 6: only the new one works. 7: \`nope\` is refused, \`teach\` works. |

| **\*\*Test Category:\*\*** | Validation (black box) |

| **\*\*Requirement:\*\*** | Accounts; parental controls |

| **\*\*Automation:\*\*** | Manual (\`AccountManagerTest.changeOwnPasswordReportsEachProblem\`, \`controlledPlayerChangesOwnPasswordWithParentPassword\`) |

| **\*\*Date Run:\*\*** | 2026-12-05 |

| **\*\*Pass/Fail:\*\*** | Pass |

| **\*\*Test Results:\*\*** | 15 of 15 checks passed. |

| **\*\*Remarks:\*\*** | Tester: Lance. |

**### VT-05**

| **\*\*Test Case Name:\*\*** | **\*\*VT-05: Example data loads\*\*** |

|---|---|

| **\*\*Test Case Description:\*\*** | The shipped \`data/\` folder loads with no setup. |

| **\*\*Test Steps:\*\*** | 1. Start the game.\<br\>2. Open HIGH SCORES.\<br\>3. Open PARENT / TEACHER.\<br\>4. Log in as kid1 and check stats and levels.\<br\>5. Log in as kid2 and check the same. |

| **\*\*Pre-Requisites:\*\*** | A clean copy of the example \`data/\` folder. |

| **\*\*Expected Results:\*\*** | 2: kid2 330 and kid1 248 on level 1. 3: both players are listed. 4: 2,393 points, levels 1–3 cleared. 5: 330 points, level 1 cleared. |

| **\*\*Test Category:\*\*** | Validation (black box) |

| **\*\*Requirement:\*\*** | 1.2 Data |

| **\*\*Automation:\*\*** | Manual |

| **\*\*Date Run:\*\*** | 2026-12-05 |

| **\*\*Pass/Fail:\*\*** | Pass |

| **\*\*Test Results:\*\*** | Every value matched. |

| **\*\*Remarks:\*\*** | Tester: Lance. |

**---**

**## 6. System Testing**

**### Approach**

We test the whole game on real machines. The focus is Windows.

**### ST-01**

| **\*\*Test Case Name:\*\*** | **\*\*ST-01: Build and test on Windows\*\*** |

|---|---|

| **\*\*Test Case Description:\*\*** | The project builds and all tests pass on Windows. |

| **\*\*Test Steps:\*\*** | 1. Clone the repository.\<br\>2. Open Command Prompt in the project folder.\<br\>3. Run \`mvnw.cmd clean test\`. |

| **\*\*Pre-Requisites:\*\*** | JDK 25 installed. |

| **\*\*Expected Results:\*\*** | BUILD SUCCESS. 277 tests, 0 failures. |

| **\*\*Test Category:\*\*** | System (black box, platform) |

| **\*\*Requirement:\*\*** | Runs on Windows |

| **\*\*Automation:\*\*** | Automated suite, started by hand |

| **\*\*Date Run:\*\*** | Not run yet |

| **\*\*Pass/Fail:\*\*** | Not run |

| **\*\*Test Results:\*\*** | Scheduled before the final submission. |

| **\*\*Remarks:\*\*** | Passed on Linux on 2026-12-05. |

**### ST-02**

| **\*\*Test Case Name:\*\*** | **\*\*ST-02: Exit dialogs\*\*** |

|---|---|

| **\*\*Test Case Description:\*\*** | EXIT asks first. YES saves and closes. NO keeps the game open. |

| **\*\*Test Steps:\*\*** | 1. Player screen: EXIT → NO.\<br\>2. Change a setting, then EXIT → YES.\<br\>3. Check \`progress.json\`.\<br\>4. Main menu: EXIT → NO, then YES. |

| **\*\*Pre-Requisites:\*\*** | Logged in as kid2. |

| **\*\*Expected Results:\*\*** | 1: the game stays open. 2: the game closes. 3: the setting is saved. 4: NO stays, YES closes. |

| **\*\*Test Category:\*\*** | System (black box) |

| **\*\*Requirement:\*\*** | Saving; exiting |

| **\*\*Automation:\*\*** | Manual |

| **\*\*Date Run:\*\*** | 2026-12-05 |

| **\*\*Pass/Fail:\*\*** | Pass |

| **\*\*Test Results:\*\*** | Every step worked. The setting was saved. |

| **\*\*Remarks:\*\*** | Tester: Lance. Run on Linux. |

**---**

**## 7. Traceability**

| Requirement | Unit | Integration | Validation | System |

|---|---|---|---|---|

| Accounts and passwords | AccountManagerTest | IT-04 | VT-01, VT-04 | ST-01 |

| Typing and scoring | GameLoopTest, ScoreTest | IT-01 | VT-02 | ST-01 |

| Levels and titans | LevelTest, BossTest | IT-02 | VT-02 | ST-01 |

| Saving, high scores, stats | LevelSaverTest, HighScoreBoardTest | IT-03 | VT-05 | ST-02 |

| Parental controls | AccountManagerTest, PlayWindowTest | IT-04 | VT-03 | ST-01 |

| Runs on Windows | | | | ST-01 |

Other rules are covered by unit tests (section 3).

**---**

**## 8. Why this is enough**

\* Every back-end class has unit tests.

\* Every layer is joined and tested bottom-up.

\* The main requirements are checked in the real game.

\* White box finds logic bugs. Black box finds requirement bugs.

\* Windows has its own system test.

**---**

**## 9. Status (2026-12-05)**

| Level | Cases | Passed | Not run |

|---|---|---|---|

| Unit | 277 | 277 | 0 |

| Integration | 4 | 4 | 0 |

| Validation | 5 | 5 | 0 |

| System | 2 | 1 | 1 (ST-01, Windows) |