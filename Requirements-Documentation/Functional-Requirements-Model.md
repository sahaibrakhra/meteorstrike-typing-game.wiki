---
title: Functional Requirements Model
---
# **Use Case Diagrams:**

<table>
<tr>
<th>Name</th>
<th>Login</th>
</tr>
<tr>
<td>Requirements</td>
<td>FR-52, FR-19, FR-27</td>
</tr>
<tr>
<td>Primary Actor</td>
<td>Player</td>
</tr>
<tr>
<td>Secondary Actor(s)</td>
<td>

Potentially the parent, if parental controls are/will (be) activated.

File System
</td>
</tr>
<tr>
<td>Goal in context</td>
<td>Player will fill in the text fields with their account credentials. If no account has been made yet, they will be prompted to create an account. During this process, parental controls can be activated for the account which will create a unique password override for all accounts stored on the local machine.</td>
</tr>
<tr>
<td>Preconditions</td>
<td>Game is either not launched or the player is on a different game screen.</td>
</tr>
<tr>
<td>Trigger</td>
<td>Game is launched or player clicks "logout" in the escape menu.</td>
</tr>
<tr>
<td>Scenario</td>
<td>

1. Player launches the game.
2. Player chooses to enter account credentials.
3. The game checks them against the file system.
4. If the player credentials do not match up in the system, upon hitting "login", then inform them that the account does not exist, please try again (go back to 2).
5. Credentials are valid, game proceed to boot the main menu.
</td>
</tr>
<tr>
<td>Alternatives</td>
<td>

At step 2, the player can alternatively select "Create". If parental controls are not setup on the local machine then:

1. Player will fill out their desired username and password in the text fields. The password must match the outlined password criteria in functional requirements.
2. Player then makes a decision to toggle parental controls. If toggled, go to 5 otherwise go to
3. Parent/player fills out desired parental controls password in prompted field.
4. Parent/player reconfirms desired password.
5. Parent/player interacts with CREATE ACCOUNT button at the bottom of the screen which will send them back to the login screen and saves their credentials to the file system.

Otherwise, if parental controls are already activated:

1. Prompt Player for parental password, continue upon valid repsonse.
2. Player will fill out their desired username and password in the text fields. The password must match the outlined password criteria in functional requirements.
3. Parent/player interacts with CREATE ACCOUNT button at the bottom of the screen which will send them back to the login screen, and credentials aare saved to the File System.
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>

* Player tries to create an account with a username that already exists.
* Player may not be an actual parent nor acting on the authority of a parent when activating parental controls on step 3.
</td>
</tr>
<tr>
<td>Priority</td>
<td>High</td>
</tr>
<tr>
<td>Activity Diagram</td>
<td>

![NOPE.drawio.png](uploads/173b3f5e343db9ad0363b006c793cc17/NOPE.drawio.png){width="900" height="576"}
</td>
</tr>
</table>

<table>
<tr>
<th>Name</th>
<th>Play Level</th>
</tr>
<tr>
<td>Requirements</td>
<td>FR-55 , FR-1, FR-20, FR-8, FR-13</td>
</tr>
<tr>
<td>Primary Actor</td>
<td>Player</td>
</tr>
<tr>
<td>Secondary Actor(s)</td>
<td>File System</td>
</tr>
<tr>
<td>Goal in context</td>
<td>The objective is for the player to successfully access and play a level.</td>
</tr>
<tr>
<td>Preconditions</td>
<td>The player is on the main menu.</td>
</tr>
<tr>
<td>Trigger</td>
<td>The player seeks to play a level.</td>
</tr>
<tr>
<td>Scenario</td>
<td>

1. Player selects a level in the level panel of the main menu.
2. Unlocked levels are loaded from the File System
3. Player presses play.
4. Player types words to destroy asteroids as they appear on screen.
5. Progress is saved to the File system
6. Player is met with the victory end results screen that informs them of their level completion and score breakdown.
</td>
</tr>
<tr>
<td>Alternatives</td>
<td>

If the player selects a boss level, then from step 3 refer to the Extra Features use case at the bottom of this page.

If the player is defeated (planet takes too much dmg from boss/asteroids) then from step 3 do:

1. Player is met with defeated end results screen that breaks down their score.
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>

* Crash occurs due to system or code errors during gameplay.
* Main menu level buttons are not properly mapped to selected levels.
* Asteroids are not properly redirected to boss due to coding error.
* Boosters not spawning due to coding bug.
</td>
</tr>
<tr>
<td>Priority</td>
<td>Very High</td>
</tr>
<tr>
<td>Activity Diagram</td>
<td>

![PlayLevel.drawio.png](uploads/6979d197e09c70ff5bb7c87aeb6e43df/PlayLevel.drawio.png){width="426" height="600"}
</td>
</tr>
</table>

<table>
<tr>
<th>Name</th>
<th>Change difficulty</th>
</tr>
<tr>
<td>Requirements</td>
<td>FR-15, FR-19</td>
</tr>
<tr>
<td>Primary Actor</td>
<td>Player</td>
</tr>
<tr>
<td>Secondary Actor(s)</td>
<td>File System</td>
</tr>
<tr>
<td>Goal in context</td>
<td>If the player finds the game too easy or too hard then they will have the functionality to lower or heighten their difficulty experience from the normal game's difficulty. The player merely needs to have the game launched and be logged in. Then they can navigate to the help menu and proceed to change their difficulty.</td>
</tr>
<tr>
<td>Preconditions</td>
<td>Game is already launched and the player is currently on the main menu.</td>
</tr>
<tr>
<td>Trigger</td>
<td>Player wants the difficulty changed.</td>
</tr>
<tr>
<td>Scenario</td>
<td>

1. Player presses the help button.
2. Player selects "Change Difficulty" in the new submenu which will prompt, using a drop down menu, for user input.
3. Players interacts with drop down menu and selects either Easy, Normal, or Hard.
4. Player presses "Save Modification" button which informs them that their changed have been made successfully in the top right corner.
5. The new difficulty is saved to the File System
</td>
</tr>
<tr>
<td>Alternatives</td>
<td>None.</td>
</tr>
<tr>
<td>Exceptions</td>
<td>

* Help button is not properly mapped to the "new" submenu.
* Player forgets to save their changes and accesses a different menu using ESC.
* The modification is unsuccessfully saved due to system error.
</td>
</tr>
<tr>
<td>Priority</td>
<td>Low</td>
</tr>
<tr>
<td>Activity Diagram</td>
<td>

![Change Difficulty Activity Diagram.drawio.png](uploads/1ffa1650568c93838908d11f4ccc55af/Change_Difficulty_Activity_Diagram.drawio.png){width="122" height="600"}
</td>
</tr>
</table>

<table>
<tr>
<th>Name</th>
<th>Change login credentials</th>
</tr>
<tr>
<td>Requirements</td>
<td>FR-19, FR-52, FR-54</td>
</tr>
<tr>
<td>Primary Actor</td>
<td>Player or Parent: User</td>
</tr>
<tr>
<td>Secondary Actor(s)</td>
<td>File System</td>
</tr>
<tr>
<td>Goal in context</td>
<td>The objective is to allow the user to change their login credentials for all future login attempts.</td>
</tr>
<tr>
<td>Preconditions</td>
<td>User must be logged in and on the main menu.</td>
</tr>
<tr>
<td>Trigger</td>
<td>User wishes to change their login credentials.</td>
</tr>
<tr>
<td>Scenario</td>
<td>

1. User locates the help button.
2. User presses the button "Change Username" or "Change Password".
3. User fills prompted text field with their current password as a verification check. It is then checked against the File System.
4. User then fills out prompted text field for new username or password.
5. User Clicks the "Save Change" button at bottom-center of screen.
6. New credentials are saved to the File System
</td>
</tr>
<tr>
<td>Alternatives</td>
<td>If user is a parent, their default page is not the main menu. In this case, they must first press the "Main Menu" Button on their interface screen.</td>
</tr>
<tr>
<td>Exceptions</td>
<td>

* New login credentials fail to save.
* User forgets their current password.
</td>
</tr>
<tr>
<td>Priority</td>
<td>Medium</td>
</tr>
<tr>
<td>Activity Diagram</td>
<td>

![ChangeLoginCredentials.drawio.png](uploads/784892c6717dce13b232769553040912/ChangeLoginCredentials.drawio.png){width="500" height="600"}
</td>
</tr>
</table>

<table>
<tr>
<th>Name</th>
<th>Reset to Default Scores</th>
</tr>
<tr>
<td>Requirements</td>
<td>FR-27, FR-52</td>
</tr>
<tr>
<td>Primary Actor</td>
<td>Parent</td>
</tr>
<tr>
<td>Secondary Actor(s)</td>
<td>File System</td>
</tr>
<tr>
<td>Goal in context</td>
<td>The objective is to allow the parent to reset all account high scores on the local machine to default scores. In other words, erase the high scores of each account and display the default scores obtained by the developers on each mission.</td>
</tr>
<tr>
<td>Preconditions</td>
<td>Parent must be logged in.</td>
</tr>
<tr>
<td>Trigger</td>
<td>Parent wishes to reset high scores to default scores.</td>
</tr>
<tr>
<td>Scenario</td>
<td>

1. Parent will select the "reset to default scores" button in the top-right corner of their screen.
2. Parent will select yes to the prompted yes, no option for verification.
3. The high scores in the File System are replaced with the defaults.
4. The game will display a message to the parent stating "success".
</td>
</tr>
<tr>
<td>Alternatives</td>
<td>If the parent hits "No", 3 will not happen and the parent will merely be returned to the default state of their interface.</td>
</tr>
<tr>
<td>Exceptions</td>
<td>

* Scores fail to reset.
* Yes, No are not properly mapped to their expected consequences.
</td>
</tr>
<tr>
<td>Priority</td>
<td>Low</td>
</tr>
<tr>
<td>Activity Diagram</td>
<td>

![ResetToDefaultScore.drawio.png](uploads/27b4a8a26706ae987e7267e509e6cfee/ResetToDefaultScore.drawio.png){width="705" height="366"}
</td>
</tr>
</table>

<table>
<tr>
<th>Name</th>
<th>View Account Statistics (Player)</th>
</tr>
<tr>
<td>Requirements</td>
<td>FR-53</td>
</tr>
<tr>
<td>Primary Actor</td>
<td>Player</td>
</tr>
<tr>
<td>Secondary Actor(s)</td>
<td>File System</td>
</tr>
<tr>
<td>Goal in context</td>
<td>The objective is to display statistical information about a player's account to the player themself.</td>
</tr>
<tr>
<td>Preconditions</td>
<td>Player is logged in and on the main menu.</td>
</tr>
<tr>
<td>Trigger</td>
<td>Player wishes to view their account statistics.</td>
</tr>
<tr>
<td>Scenario</td>
<td>

1. Player interacts with the statistics panel in the top-right corner of the screen.
2. The stats are loaded from the File System.
3. Statistics panel expands for the player to view rigorous data about their gameplay.
4. Player clicks "Close" at the bottom center of the statistics panel.
</td>
</tr>
<tr>
<td>Alternatives</td>
<td>None.</td>
</tr>
<tr>
<td>Exceptions</td>
<td>

* Main menu interface does not properly morph to expand the statistics window as intended.
</td>
</tr>
<tr>
<td>Priority</td>
<td>Medium</td>
</tr>
<tr>
<td>Activity Diagram</td>
<td>

![ViewAccountStatisticsPlayer.drawio.png](uploads/2cf4d1cd73afa78c777d7a95c9388e6c/ViewAccountStatisticsPlayer.drawio.png){width="584" height="386"}
</td>
</tr>
</table>

<table>
<tr>
<th>Name</th>
<th>Play Tutorial</th>
</tr>
<tr>
<td>Requirements</td>
<td>FR-31, FR-39, FR-51</td>
</tr>
<tr>
<td>Primary Actor</td>
<td>Player</td>
</tr>
<tr>
<td>Secondary Actor(s)</td>
<td>N/A</td>
</tr>
<tr>
<td>Goal in context</td>
<td>The objective is to give a guided level simulation to inform the player on how to play the game.</td>
</tr>
<tr>
<td>Preconditions</td>
<td>Player is logged in and on the main menu.</td>
</tr>
<tr>
<td>Trigger</td>
<td>Player wishes to play the game for the first time OR they wish to revisit the tutorial level.</td>
</tr>
<tr>
<td>Scenario</td>
<td>

1. Upon logging in, the program will check if it is the first time logging in for the user
2. If yes, the program will initiate the tutorial sequence
3. The tutorial levels load in
4. The user is prompted with the sample word "asteroid"
5. The player does this repeatedly until they successfully complete the objective
6. The system returns the player to the main menu upon completion
</td>
</tr>
<tr>
<td>Alternatives</td>
<td>There is a skip tutorial button at any point which allows the user to exit the tutorial sequence</td>
</tr>
<tr>
<td>Exceptions</td>
<td>

* The tutorial level fails to load from the File System.
* The system fails to detect the player's keyboard input during the typing prompt.
* The system crashes or encounters a coding error during the guided simulation.
</td>
</tr>
<tr>
<td>Priority</td>
<td>High</td>
</tr>
<tr>
<td>Activity Diagram</td>
<td>

![Tutorial.drawio.png](uploads/a3547f188b28f6be2604921c94d30416/Tutorial.drawio.png){width="429" height="600"}
</td>
</tr>
</table>

<table>
<tr>
<th>Name</th>
<th>Parental Logins</th>
</tr>
<tr>
<td>Requirements</td>
<td>FR-52, FR-19</td>
</tr>
<tr>
<td>Primary Actor</td>
<td>Parent</td>
</tr>
<tr>
<td>Secondary Actor(s)</td>
<td>File System</td>
</tr>
<tr>
<td>Goal in context</td>
<td>The objective is to allow parental accounts to be logged into and to let the parental password to act as an account login override for any account stored on the local system.</td>
</tr>
<tr>
<td>Preonditions</td>
<td>Parental controls must be enabled on the local system. Game must be booted and on the login screen.</td>
</tr>
<tr>
<td>Trigger</td>
<td>Parent either boots the game or navigates to the login screen via esc menu.</td>
</tr>
<tr>
<td>Scenario</td>
<td>

1. Parent enters login credentials. By default, parental account username is "Parent".
2. Parent clicks "login" at the bottom center of the screen.
3. Credentials are checked against the File System.
4. Parent is redirected to the main menu screen.
</td>
</tr>
<tr>
<td>Alternatives</td>
<td>If credentials are wrong, display error message and loop back to 1.</td>
</tr>
<tr>
<td>Exceptions</td>
<td>

* Credentials are not properly saved on the system, or somehow mismatched due to coding error which causes the account to be "lost".
* Parent does not remember their credentials.
</td>
</tr>
<tr>
<td>Priority</td>
<td>Low</td>
</tr>
<tr>
<td>Activity Diagram</td>
<td>

![ParentalLogins.drawio.png](uploads/6fa1133e012f91320afce745eace8ee5/ParentalLogins.drawio.png){width="397" height="392"}
</td>
</tr>
</table>

<table>
<tr>
<th>Name</th>
<th>Accessing the Main Menu</th>
</tr>
<tr>
<td>Requirements</td>
<td>FR-18, FR-21, FR-60, NFR-27</td>
</tr>
<tr>
<td>Primary Actor</td>
<td>Player</td>
</tr>
<tr>
<td>Secondary Actor(s)</td>
<td>N/A</td>
</tr>
<tr>
<td>Goal in context</td>
<td>The objective is to allow the player to access the main menu while on any game screen.</td>
</tr>
<tr>
<td>Preonditions</td>
<td>Game is booted.</td>
</tr>
<tr>
<td>Trigger</td>
<td>Player is logged in and on a game screen other than the main menu.</td>
</tr>
<tr>
<td>Scenario</td>
<td>

1. Player presses ESC or clicks the main menu button in top left corner of screen.
2. Player selects "Return to Main Menu" button.
</td>
</tr>
<tr>
<td>Alternatives</td>
<td>

If the player is in a level:

1. Player presses ESC or clicks the main menu button in top left corner of screen.
2. Player selects "Return to Main Menu" button.
3. Game displays "Yes", "No" prompt.
4. If player engages with yes then return to main menu otherwise loop back to 1.
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>

* Player accidentally hits yes during a level despite not wanting to lose their current progress.
* Return to main menu is not properly mapped to the main menu.
</td>
</tr>
<tr>
<td>Priority</td>
<td>High</td>
</tr>
<tr>
<td>Activity Diagram</td>
<td>

![Accessing Main Menu Activity Diagram.drawio.png](uploads/7b235cb0b44cca0a2d9acc840f2d6e0d/Accessing_Main_Menu_Activity_Diagram.drawio.png){width="415" height="600"}
</td>
</tr>
</table>

<table>
<tr>
<th>Name</th>
<th>Setting Gameplay Time Limits</th>
</tr>
<tr>
<td>Requirements</td>
<td>FR-17, FR-19, FR-52, NFR-5</td>
</tr>
<tr>
<td>Primary Actor</td>
<td>Parent</td>
</tr>
<tr>
<td>Secondary Actor(s)</td>
<td>File System</td>
</tr>
<tr>
<td>Goal in context</td>
<td>The objective is to allow parents (figures of authority) to set gameplay time limits on accounts stored to the local machine. This way, use can be regulated.</td>
</tr>
<tr>
<td>Preonditions</td>
<td>Parent is logged into their account and on the Parental Controls screen (Default screen for parental accounts).</td>
</tr>
<tr>
<td>Trigger</td>
<td>Parent wishes to set game time limits on certain accounts.</td>
</tr>
<tr>
<td>Scenario</td>
<td>

1. Parent clicks on an account in the statistics overview table.
2. Parent is redirected to a more detailed profile for the account.
3. Parent clicks "Time Limit" button on the account that will be to the right of the account's statistics.
4. Parent clicks drop down box in new prompt that allows them to choose either a weekly or daily restriction.
5. Parent enters time limit, in hour, that the account is permitted to play on a daily/weekly basis.
6. Parent engages with "Save Changes" at the bottom center of the prompt window.
7. The time limit is saved to the File System.
</td>
</tr>
<tr>
<td>Alternatives</td>
<td>None.</td>
</tr>
<tr>
<td>Exceptions</td>
<td>

* Overview table is not showing all accounts.
* Buttons not properly mapped to expected redirections.
* Parent enters unintended restriction (100 hours instead of 12).
* Parent forgets to save changes.
</td>
</tr>
<tr>
<td>Priority</td>
<td>Very Low</td>
</tr>
<tr>
<td>Activity Diagram</td>
<td>

![SettingGameplayTimeLimits.drawio.png](uploads/29a13d9d7a0f971bec2584f14075cc5e/SettingGameplayTimeLimits.drawio.png){width="900" height="382"}
</td>
</tr>
</table>

<table>
<tr>
<th>Name</th>
<th>Saving Account Progress</th>
</tr>
<tr>
<td>Requirements</td>
<td>FR-8, FR-13, NFR-5, NFR-15</td>
</tr>
<tr>
<td>Primary Actor</td>
<td>Player</td>
</tr>
<tr>
<td>Secondary Actor(s)</td>
<td>File System</td>
</tr>
<tr>
<td>Goal in context</td>
<td>The objective is to force autosaves upon triggers being met by the player.</td>
</tr>
<tr>
<td>Preonditions</td>
<td>Level is in progress for the player.</td>
</tr>
<tr>
<td>Trigger</td>
<td>Player finishes a level, whether in defeat or victory. OR player enters a boss sequence after destroying required threshold of asteroids.</td>
</tr>
<tr>
<td>Scenario</td>
<td>

1. Player has completed the level by destroying the required number of asteroids and, if there's a boss, bringing the boss's HP down to 0.
2. Player sees "autosave in progress" message in the top right corner
3. File System is accessed on the player's hardware for their progress to be saved.
4. Progress is saved.
5. Message in top-right corner states "Success".
6. Player recieves information about their performance on the end game screen.
</td>
</tr>
<tr>
<td>Alternatives</td>
<td>None.</td>
</tr>
<tr>
<td>Exceptions</td>
<td>

* Game does not successfully save (eg. hard drive is somehow maxed out, code error, etc).
* Game fails to detect the triggers for it to initiate the autosave.
</td>
</tr>
<tr>
<td>Priority</td>
<td>Very High</td>
</tr>
<tr>
<td>Activity Diagram</td>
<td>

![SavingAccountProgress.drawio.png](uploads/9bbd2211a7f0adb477e81b03e650303e/SavingAccountProgress.drawio.png){width="821" height="566"}
</td>
</tr>
</table>

<table>
<tr>
<th>Name</th>
<th>Boss Spawns & Boosters (Extra Features)</th>
</tr>
<tr>
<td>Requirements</td>
<td>FR-8, FR-10, FR-13, FR-14, NFR-5</td>
</tr>
<tr>
<td>Primary Actor</td>
<td>Player</td>
</tr>
<tr>
<td>Secondary Actor(s)</td>
<td>File System</td>
</tr>
<tr>
<td>Goal in context</td>
<td>The objective is to force autosaves upon triggers being met by the player.</td>
</tr>
<tr>
<td>Preonditions</td>
<td>Player is in a "boss" level.</td>
</tr>
<tr>
<td>Trigger</td>
<td>Player destroys a sufficient number of asteroids.</td>
</tr>
<tr>
<td>Scenario</td>
<td>

1. Player destroys sufficient number of asteroids.
2. Boss spawns in player's current level and starts attacking the planet with an attack cooldown.
3. The progress is autosaved to the File System.
4. Player redirects asteroids towards boss by typing their associated words in order to damage them.
5. Player types capslock asteroids in order to obtain the grapeshot effect.
6. Player uses grapeshot to direct multiple asteroids to the boss at a time.
7. Player damages the boss to 0 HP.
8. Player is redirected to the victory end level results screen.
</td>
</tr>
<tr>
<td>Alternatives</td>
<td>If the player does not destroy the boss before they destroy the planet then the player will be redirected to the defeat screen.</td>
</tr>
<tr>
<td>Exceptions</td>
<td>

* Asteroids are not properly redirected to the boss.
* Grapeshot does not work properly.
* Boss doesn't spawn.
* Boss doesn't wait between attacks.
* Asteroid threshold is not properly monitored.
</td>
</tr>
<tr>
<td>Priority</td>
<td>Very High</td>
</tr>
<tr>
<td>Activity Diagram</td>
<td>

![ExtraFeatures.drawio.png](uploads/ae59cc3ed83234e1ef118ac91c74f348/ExtraFeatures.drawio.png){width="533" height="600"}
</td>
</tr>
</table>

