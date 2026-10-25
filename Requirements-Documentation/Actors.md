---
title: Actors
---
<table>
<tr>
<td>

**Actor**
</td>
<td>

**Description**
</td>
<td>

**Aliases**
</td>
<td>

**Inhertis**
</td>
<td>

**Actor type**
</td>
<td>

**Active/Passive**
</td>
</tr>
<tr>
<td>Player</td>
<td>The player is a child or student aged 8 and up who is someone learning to type under adult supervision. Their goal is to improve the speed and accuracy of typing by beating levels and earning high scores. The main interactions for the player are logging in, picking a level, playing (typing words on asteroids, collecting powerups), and viewing their stats and high scores. The player will not be able to manage accounts or reset passwords and stats</td>
<td>Child, Student</td>
<td>None</td>
<td>Person</td>
<td>Active</td>
</tr>
<tr>
<td>Parent/Teacher</td>
<td>The Parent/Teacher is someone supervising one or more players, a parent at home or a teacher in a classroom. The goal is tracking players' progress and managing their accounts. Their exclusive actions include accessing the password-protected controls, viewing players' stats, creating accounts, resetting passwords and stats, resetting the high score table, and setting play time limits. They can also play the game like a normal player</td>
<td>Guardian, Supervisor</td>
<td>Player</td>
<td>Person</td>
<td>Active</td>
</tr>
<tr>
<td>File System </td>
<td>The File System isn't part of the game. It's storage built into the computer's operating system. The game doesn't build it or control how it physically stores things. It asks the operating system to save or open files. It holds all the data that has to survive after the game is closed. It is used when the game needs: Reading: when a player logs in and when their progress loads so they can pick a level. Writing: when an account is created, when a level is completed, when a new high score is set, when the game exits, when Parent/Teacher changes accounts or resets stats. It never starts anything on its own. It doesn't decide to save, load, or contact the game. Just sits there until the game asks it to read or write something, then responds.</td>
<td>Local storage</td>
<td>None</td>
<td>External System</td>
<td>Passive</td>
</tr>
</table>

