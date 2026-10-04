---
title: Functional Requirements
---
## Core Gameplay (3.1.1)

| ID | Requirement | Spec Ref |
|----|-------------|----------|
| FR-1 | The game shall display a word on each asteroid and destroy the asteroid when the player types its word correctly. | 3.1.1.1 |
| FR-2 | The game shall move asteroids downward from the top of the screen toward the planet at the bottom. | 3.1.1.2 |
| FR-3 | If an asteroid reaches the planet before its word is typed, the game shall remove the asteroid and reduce the planet shield by one bar. | 3.1.1.2, 3.1.1.7 |
| FR-4 | The game shall increase asteroid fall speed and spawn rate as the player destroys more asteroids within a level. | 3.1.1.4 |
| FR-5 | The game shall draw words from a word bank of at least 1000 words, grouped into difficulty tiers by length and complexity. | 3.1.1.3 |
| FR-6 | The game shall not repeat a word until at least 20 other words have been shown. | 3.1.1.3 |
| FR-7 | The game shall provide at least three levels, each using harder word tiers and faster asteroids than the one before. | 3.1.1.4 |
| FR-8 | The game shall mark a level complete when the player reaches a threshold of asteroids destroyed without losing all shield bars. This threshold will vary from level to level. | 3.1.1.4 |
| FR-9 | The game shall provide at least two powerups (e.g. Slow Time, which slows all asteroids for 5 seconds, and Mega Blast, which destroys every asteroid on screen). | 3.1.1.5 |
| FR-10 | The game shall spawn special powerup asteroids at random, which grant their powerup when the player types their word. | 3.1.1.5 |
| FR-11 | The game shall award points for each destroyed asteroid based on the word's length. | 3.1.1.6 |
| FR-12 | The game shall deduct 5 points for each incorrect keystroke. | 3.1.1.6 |
| FR-13 | The game shall end the level and show a Game Over screen when the shield reaches zero bars, and the player must restart the level to continue. | 3.1.1.7 |
| FR-14 | The game shall provide boss levels for which the gameplay will be standard until the threshold for asteroids destroyed is reached. From here, asteroids will no longer be blown up and instead, upon successfully typing the associated word, will be redirected to the boss's HP bar. The time power up will no longer spawn and shall be replaced by "Grapeshot" power up: successfully redirecting an asteroid will cause an area of effect in which all asteroids within a specified radius will also be redirected to the boss. | 3.1.1.8 |
| FR-15 | The game shall have two difficulties: Normal & Hardcore. | 3.1.1.9 |

## User Interface (3.1.2)

| ID | Requirement | Spec Ref |
|----|-------------|----------|
| FR-16 | The game shall provide a graphical user interface built with Java Swing. | 3.1.2 |
| FR-17 | The game shall include at least seven screens: Main Menu, Tutorial, Login, Player, Gameplay, High Scores, and Parent/Teacher controls. | 3.1.2.1 |
| FR-18 | The game shall let the user navigate between all screens by clicking a button with the mouse. | 3.1.2.2 |
| FR-19 | The game shall let the user select options and fill in forms (e.g.login, account creation) using the mouse | 3.1.2.2 |
| FR-20 | The game shall capture keyboard input during gameplay so the player can type the words on the asteroids | 3.1.2.3 |
| FR-19 | The game shall let the user press Esc to return to the previous screen from any screen except the Main Menu | 3.1.2.4 |
| FR-21 | The game shall let the user move between buttons with Tab or the arrow keys and activate the selected button with Enter | 3.1.2.4 |
| FR-22 | The game shall let the user press 0 during gameplay to pause the game | 3.1.2.4 |
| FR-23 | The game shall highlight a button when the mouse hovers over it, or it is selected with the keyboard. | 3.1.2.5 |
| FR-24 | The game shall show a visual effect when a button is clicked | 3.1.2.5 |
| FR-25 | The game shall show a visual effect (example: an explosion) when an asteroid is destroyed and flashes the entire planet when an asteroid hits the planet. | 3.1.2.5 |

## Main menu (3.1.3)

| ID | Requirement | Spec Ref |
|----|-------------|----------|
| FR-26 | The game shall display a Main Menu screen when the application starts. | 3.1.3 |
| FR-27 | The Main Menu shall display the title of the game. | 3.1.3 |
| FR-28 | The Main Menu shall provide a Login button that opens the Login screen. | 3.1.3.1 |
| FR-29 | The Main Menu shall provide a High Scores button that opens the High Scores screen | 3.1.3.2 |
| FR-30 | The Main Menu shall provide a Tutorial button that opens the Tutorial screen. | 3.1.3.3 |
| FR-31 | The Main Menu shall provide a Parent/Teacher Controls button that opens the Parent/Teacher login prompt | 3.1.3.4 |
| FR-32 | The Main Menu shall provide an Exit button that saves all data and closes the application. | 3.1.3.5, 3.1.1.3 |
| FR-33 | The Main Menu shall display a sprite of the planet and asteroids that represents the game. | 3.1.3 |
| FR-34 | The Main Menu shall display the names of the developers: Sahaib, Mayar, Rayan, Ettore, and Lance | 3.1.3 |
| FR-35 | The Main Menu shall display the team number (Group 1) | 3.1.3 |
| FR-36 | The Main Menu shall display the term the game was created (Fall 2026) | 3.1.3 |
| FR-37 | The Main Menu shall state that the game was created as part of CS2212 at Western University | 3.1.3 |

## Instructions and/or Tutorial (3.1.4)

| ID | Requirement | Spec Ref |
|----|-------------|----------|
| FR-38 | The game shall provide a Tutorial screen that explains how to play the game and use the application | 3.1.4.1 |
| FR-39 | The Tutorial shall explain the goal of the game: type the word on each asteroid to destroy it before it hits the planet. | 3.1.4.2 |
| FR-40 | The Tutorial shall explain what happens when the planet reaches zero bars | 3.1.4.3 |
| FR-41 | The Tutorial shall explain each powerup, what it does, and how to get it | 3.1.4.4 |
| FR-42 | The Tutorial shall explain how points are earned and lost, and how high scores work. | 3.1.4.5 |
| FR-43 | The Tutorial shall explain the levels and how diffucuilty increases | 3.1.4.6 |
| FR-44 | The Tutorial shall explain how to log in, choose a level and save progress. | 3.1.4.7 |
| FR-45 | The Tutorial shall list the keybord shortcuts | 3.1.4.8 |
| FR-46 | The Tutorial shall include pictures of the game (e.g. asteroids, powerups, the health bar) next to the explanations | 3.1.4.9 |
| FR-47 | The Tutorial shall be split into pages with Next and Prevoius buttons to move between them. | 3.1.4.10 |
| FR-48 | The Tutorial shall show the current page number and the total number of pages | 3.1.4.11 |
| FR-49 | The Tutorial shall provide a Back button that returns the user to the Main Menu from any page | 3.1.4.12 |
| FR-50 | The Tutorial shall provide a short level simulation that is impossible to lose (infinite planet shield). It will feature all of the game's mechanics such as powerups and bosses. | 3.1.4.13 |

## Player Screen (3.1.5)

| ID | Requirement | Spec Ref |
|----|-------------|----------|
| FR-51 | The game shall open with a login screen. All players must login using custom credentials. A "parental controls" option will be added upon account creation that will attach a parental interface to the account. This interface can only be accessed using a parental key, which will be generated at account creation. Accounts marked with parental controls can only have their credentials and statistics modified on the parental interface. | 3.1.5.1 |
| FR-52 | The player-screen shall show the player name and some typing statistics in the top-right corner. Clicking the typing statistics will expand the menu and show a more detailed breakdown. | 3.1.5.2 |
| FR-53 | The player-screen shall show a logout button, parental interface button, and a help button in the top-left corner. | 3.1.5.3 |
| FR-54 | The player-screen shall show a level selection menu in the center. It will be a rectangular box sectioned into two rows of squares with equal area. The rectangular box will have margins on each side to ensure it does not span the entire screen. Each level will have an information icon "i" that upon being toggled will display a small box conveying level details. The bottom border of the rectangular box will have a "Play" button that will play the currently selected level. | 3.1.5.4 |
| FR-55 | The player-screen shall have a dynamic background that will be set to whichever level is selected. By default, it is set as the current level needed to progress the game. | 3.1.5.5 |
| FR-56 | The player-screen shall display the game's title at the center-top of the screen with the developer names under it. | 3.1.5.6 |
| FR-57 | The player-screen shall display the semester and course code the game was completed in at the bottom-left corner. Additionally, it will state "Western University". | 3.1.5.7 |
| FR-58 | Upon selecting "Play", GUI elements will be replaced by gameplay and level specific details. | 3.1.5.8 |
| FR-59 | "ESC" shall display a small menu with options: "Main Menu", "Logout", "Exit Game". Each of these is self-explanatory. | 3.1.5.9 |

Here's a rough sketch of the player screen

* ![Player-Screen-Drawing.jpeg](uploads/103a283a1bf4814eba6e65865e135cf7/Player-Screen-Drawing.jpeg){width="249" height="331"}

  Drawing made by Sahaib

  ## Login Screen / Multiple User Support (3.1.6)

  <table>
  <tr>
  <th>ID</th>
  <th>Requirement</th>
  <th>Spec Ref</th>
  </tr>
  <tr>
  <td>FR-60</td>
  <td>To support multiple users, the game shall store player progress in a .json file. Each save file will be an account.</td>
  <td>3.1.6.1</td>
  </tr>
  <tr>
  <td>FR-61</td>
  <td>The login screen shall prompt for username and password. Mismatched user input will trigger an error message in the top-right corner that will state "Wrong password or username".</td>
  <td>3.1.6.2</td>
  </tr>
  <tr>
  <td>FR-62</td>
  <td>The background shall be a static colour that is TBD. The login text prompt shall be rectangular with some space between each other.</td>
  <td>3.1.6.3</td>
  </tr>
  <tr>
  <td>FR-63</td>
  <td>The login screen shall have a "create" button that will allow someone to create a new account. Upon pressing, users will be redirected to the account creation page.</td>
  <td>3.1.6.4</td>
  </tr>
  <tr>
  <td>FR-64</td>
  <td>The account creation page shall display prompts for the desired username and password. Moreover, there will be a togglable check box, beneath the text prompts, indicating the optional "Parent(al)" controls with a parent password prompt. Finally, a "Create Account" button will appear at the bottom-center of the page.</td>
  <td>3.1.6.5</td>
  </tr>
  <tr>
  <td>FR-65</td>
  <td>If parental controls are toggled, the account creation screen shall prompt the parent for a desired password. It will then prompt a reconfirmation of this password.</td>
  <td>3.1.6.6</td>
  </tr>
  <tr>
  <td>FR-66</td>
  <td>

  The password shall have the following constraints:
  * minimum 6 chars.
  * minimum two special char (eg. "!", "@", etc)
  * minimum 1 numerical char.

  Failure to adhere shall display and error message in the top-right corner stating "Password too simple" and they will be unable to progress past the account creation screen.
  </td>
  <td>3.1.6.7</td>
  </tr>
  <tr>
  <td>FR-67</td>
  <td>Successful account creation shall lead the player back to the login screen to prompt for username and password.</td>
  <td>3.1.6.8</td>
  </tr>
  <tr>
  <td>FR-68</td>
  <td>Successful login shall redirect the player to the main menu.</td>
  <td>3.1.6.9</td>
  </tr>
  </table>

  Here's a rough sketch on how the login screen will look like

  ![Login-Screen-Drawing.jpeg](uploads/4c90b76a112d8a15843d7e0a2234a6f5/Login-Screen-Drawing.jpeg){width="450" height="600"}

  Drawing made by Sahaib

## **Account Management (3.1.7)**

<table>
<tr>
<th>ID</th>
<th>Requirement</th>
<th>Spec Ref</th>
</tr>
<tr>
<td>FR-69</td>
<td>If any account is created with the parental controls toggled, the created parental password will act as an override for all accounts on the local system. The parental account is unique; no others can be made once one it is setup.</td>
<td>3.1.7.1</td>
</tr>
<tr>
<td>FR-70</td>
<td>If an account is created with parental controls, then no new accounts can be made on the local system without the parental password. This shall be prompted upon pressing "create". The process then resumes as normal except if parental controls is toggled for the account, it will attach the account to the already created parental password rather than prompting for a new parental password.</td>
<td>3.1.7.2</td>
</tr>
<tr>
<td>FR-71</td>
<td>The main menu shall have a "parent" button. If an account is attached to the parental password, then account statistics and statistics can ONLY be modified here. Otherwise, the "parent" button will display the message "no parental controls setup for this account." in the top-right corner of the screen.</td>
<td>3.1.7.3</td>
</tr>
<tr>
<td>FR-72</td>
<td>

To manage credentials for an account that doesn't have parental controls, users must press the "help" option which will redirect them to "tutorial, modify typing statistics, change credentials". Engaging with "change credentials" will pop up a menu with "change password" or "change username" as options. Pressing either will create a prompt box requesting for the new password/username. A reconfirmation textbox will appear in the case of a password change.

"Modify Statistics" will open a menu displaying the accounts current typing statistics. There will be a reset button for each statistic and a master reset button to wipe all statistics at once.

If parental controls are active, then the help menu will only display "Tutorial".
</td>
<td></td>
</tr>
<tr>
<td>FR-73</td>
<td>

If an account is created with the parental controls toggled, for the first time, then a message will appear stating

"\*\*Parental account information (Make sure to write down)\*\*

* Username: Parent
* Password: (user created password)"

This message will have a checkbox stating "I have written down these credentials" which will allow the pop up message to be closed. Failure to interact with this message will prevent being redirected to the login screen until action is taken.
</td>
<td>3.1.7.4</td>
</tr>
<tr>
<td>FR-74</td>
<td>Logging into the parental account shall take the user to the parental interface where they can see and manage all accounts toggled with parental controls.</td>
<td>3.1.7.5</td>
</tr>
</table>

## Saving Player Progress (3.1.8) 

<table>
<tr>
<th>ID</th>
<th>Requirement</th>
<th>Spec Ref</th>
</tr>
<tr>
<td>FR-75</td>
<td>The game shall use an automatic saving model for which the game will only be saved upon successful completion of a level. </td>
<td>3.1.8.1</td>
</tr>
<tr>
<td>FR-76</td>
<td>Players shall be notified of a save in progress via a concise message in the top-right corner stating “saving...”. Once the process is over, the message will be updated to say, “Game successfully saved.” </td>
<td>3.1.8.2</td>
</tr>
<tr>
<td>FR-77</td>
<td>

The save file shall contain:

* Record of completed levels. 
* Current level: Game will be resumed at the start of their last level that is not yet completed. 
* Typing statistics: See section 3.1.12
* Settings: account password, account name, gameplay difficulty, interface modifications.
* Parental controls toggle: Either true or false for each account save file.
</td>
<td>3.1.8.3</td>
</tr>
</table>

* Typing statistics: Lifetime asteroids destroyed (words typed), lifetime Asteroid boosters used, lifetime bosses defeated, lifetime hours played, lifetime incorrect keystrokes, best wpm in each level, best WPM of all time . We will also include session versions of each of these statistics. 
* Settings: account password, account name, gameplay difficulty, interface modification options, about. The user will be directed to a menu displaying profile, gameplay. The profile section will allow for password reset, username change. Gameplay will be used to modify difficulty and interface setup. There are two difficulties: normal & hardcore.

## High Scores(3.1.9)

| ID | Requirement | Spec Ref |
|----|-------------|----------|
| FR-78 | The game shall reward a player with points based on the words they take down, their complexity, and the size of the asteroid. | 3.1.9 |
| FR-79 | The game shall reward a player with 10 points for each small asteroid it takes down. | 3.1.9 |
| FR-80 | The game shall reward a player with 50 points for each medium-sized asteroid. | 3.1.9 |
| FR-81 | The game shall reward a player with 100 points for each big asteroid. | 3.1.9 |
| FR-82 | The game shall save each player's highest score and shall update the high score when the player gets a new high score and store it as part of their progress. | 3.1.9 |
| FR-83 | The game shall keep a high score table for all players. | 3.1.9 |
| FR-84 | The high score table shall contain the list of players usernames and the scores for the 10 players. | 3.1.9 |
| FR-85 | The game shall show the current score during gameplay | 3.1.9 |
| FR-86 | The game shall show a high score table on its own screen from the main menu | 3.1.9 |

## Gameplay Screen (3.1.10)

| ID | Requirement | Spec Ref |
|----|-------------|----------|
| FR-87 | The background shall be a night sky with stars. | 3.1.10.1 |
| FR-88 | There shall be a sprite of a planet at the bottom-center of the screen which will act as the player's health bar. | 3.1.10.2 |
| FR-89 | Asteroids shall fall from the top of the screen towards the planet as sprites. They will have an animated rotation. | 3.1.10.3 |
| FR-90 | Each asteroid shall have a word. The letters will be highlighted as the player types them in successfully. | 3.1.10.4 |
| FR-91 | A current sore tracker shall be attached to the top-right of the screen. | 3.10.5 |
| FR-92 | Top-left of the screen shall have "exit to main menu" which will create a confirmation prompt upon engaging. | 3.10.6 |
| FR-93 | There shall be a status bar at the bottom of the screen. It will be a rectangular box that runs along the very bottom of the screen, spanning the entire width. Active powerups shall be displayed here with icons. | 3.10.7 |
| FR-94 | The status bar shall have a background colour that represent the shields of the planet. The entire status bar will be a shade of green at the start of each level. As the planet takes damage, it will gradually turn to yellow to red. | 3.10.8 |
| FR-95 | WPM will also be displayed on the status bar. | 3.10.9 |
| FR-96 | If the planet loses all HP or the player successfully beats the mission, the player shall see a game over screen that will show their typing statistics for that attempt. It will also provide options to restart the level, progress to next level (if possible), or return to the main menu. | 3.10.10 |

Heres a rough sketch of how the game screen will look like

![Gameplay-screen-drawing.jpeg](/courses/2026/09/COMPSCI2212/group01/-/wikis/uploads/6d8d1e442e3671f9d76d4890ba540798/Gameplay-screen-drawing.jpeg){width="450" height="600"}

Drawing made by Sahaib

## Parental/Teacher Controls (3.1.11)

| ID | Requirement | Spec Ref |
|----|-------------|----------|
| FR-97 | Please refer to sections 3.1.6 & 3.1.7 | 3.1.11.1 |
| FR-98 | The parental account interface shall display each account in a table where the first column will be usernames, second column shall be current progression, and third columns shall be their accumulated score from each level. Engaging with a row shall redirect the parent user to a detailed report on each account that includes their typing statistics, current progression, and the ability to reset any statistics or credentials. | 3.1.11.2 |
| FR-99 | Detailed player reports shall have a toggle button to limit play time. Enabling the toggle shall request the time limit in minutes for the specified account. | 3.1.11.3 |
| FR-100 | The parental interface shall have a reset to default scores button at the top-right corner. | 3.1.11.4 |

## Typing Statistics (3.1.12) 

| ID | Requirement | Spec Ref |
|----|-------------|----------|
| FR-101 | The game shall record lifetime words typed as "asteroids destroyed". | 3.1.12.1 |
| FR-102 | The game shall record capitalized words typed as "asteroid boosters used" | 3.1.12.2 |
| FR-103 | The game shall record lifetime bosses defeated. | 3.1.12.3 |
| FR-104 | The game shall record lifetime hours played (in level). | 3.1.12.4 |
| FR-105 | The game shall record lifetime incorrect keystrokes. | 3.1.12.5 |
| FR-106 | The game shall record best WPM in each level and best WPM of all time. | 3.1.12.6 |
| FR-107 | The game shall record accuracy: total correct chars typed divided by total chars typed. | 3.1.12.7 |
| FR-108 | The game shall include session versions of all the above statistics. Session is defined as the elapsed time between logging in and logging out (a play session). | 3.1.12.8 |
| FR-109 | The statistics screen on the main menu shall only display session statistics. However, if the player engaged with the statistics screen, then it will expand to show the lifetime versions. | 3.1.12.9 |

## Housekeeping & Error Handling (3.1.13)

| ID | Requirement | Spec Ref |
|----|-------------|----------|
| FR-110 | The game shall be locked to a fix window resolution of 1920x1080 to ensure everything scales properly. | 3.1.13.1 |
| FR-111 | A consistent exit/log-out button will be anchored in the top-left corner of the screen across all menus and interfaces.  | 3.1.13.2 |
| FR-112 | Upon clicking the exit button, the application will intercept the closure and prompt the user with a dialog box confirming whether they wish to save their progress/data or exit without saving.  | 3.1.13.3 |
| FR-113 | The application will safely write the relevant state data (e.g., high scores, current level, settings) to a local file based on the user's selection before fully terminating the application process, ensuring data is available upon the next launch.  | 3.1.13.4 |
| FR-114 | Any software errors raised by the application will immediately pause the active game state to prevent unhandled crashes to the desktop. | 3.1.13.5 |
| FR-115 | The system will display a dedicated error screen containing a clear, simple English explanation of the fault, alongside a designated button that safely flushes the error and returns the user to the main menu. | 3.1.13.6 |
| FR-116 | All text fields requiring user input (such as player name entry for high scores) will be strictly validated to accept only expected character types (e.g., standard alphanumeric characters).  | 3.1.13.7 |
| FR-117 | Input fields will feature hard character limits to prevent buffer overflow vulnerabilities. Any invalid keystrokes will be immediately rejected or trigger a localized warning prompt to guide the user to the correct input format. | 3.1.13.8 |


## Two Extra Functional Requirements (3.1.14)

| ID | Requirement | Spec Ref |
|----|-------------|----------|
| FR-118 | The game shall start a boss fight after the player destroys all 20 asteroids in a level. | 3.1.14 |
| FR-119 | The game shall display the boss with a distinct sprite, larger than regular asteroids, along with a health bar showing its remaining health. | 3.1.14 |
| FR-120 | The game shall display one word at a time on the boss. Each correctly typed word shall reduce the boss's health by the number of characters in that word.  | 3.1.14 |
| FR-121 | The game shall increase the boss's starting health with each level (50 on easy, 75 on medium, 100 on hard) | 3.1.14 |
| FR-122 | The boss shall attack the planet every 8 seconds, doing double the shield damage of a regular asteroid.  | 3.1.14 |
| FR-123 | When the boss's health reaches zero, the game shall show the level complete screen and unlock the next level. | 3.1.14 |
| FR-124 | If the health reaches zero during a boss fight, the game shall end and show the game over screen. | 3.1.14 |
| FR-125 | The game shall play background music during gameplay. | 3.1.14 |
| FR-126 | The game shall play a faster background track in each new level and a separate track during boss fights.  | 3.1.14 |
| FR-127 | The game shall play a sound effect when an asteroid is destroyed. | 3.1.14 |
| FR-128 | The game shall play a sound effect when the player collects a power-up. | 3.1.14 |

