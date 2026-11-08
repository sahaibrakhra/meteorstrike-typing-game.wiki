---
title: Design Documentation/File Formats
---
## 5.1 Overview

All game data will be saved in JSON files. We chose JSON because it is easy to read, easy to debug, and matches the way data is stored in Java objects. We will use the Gson library to convert our Java objects into JSON when saving, and back into Java objects when loading. All files are stored locally in a data/ folder inside the game's directory.

## 5.2 File Layout

| File | Purpose |
|------|---------|
| data/players/\<username\>/credentials.json | Login information for one account and parental control settings for one account. |
| data/players/\<username\>/progress.json | Difficulty, level progress, and settings for one account. |
| data/players/\<username\>/statistics.json | Typing statistics for one account. |
| data/highscores.json | The top 10 scores for each level, plus default developer scores. |
| data/settings.json | Game-wide settings, such as parental passwords. |

Each account has its own folder with three files, so the game only needs to update the file that changed. Each account's folder is named after its username, and if a player changes their username, the folder is renamed to match.

## 5.3 File Contents

credentials.json

Stores the account's login information and parental control setttings.

| Field | Type | Description |
|-------|------|-------------|
| username | String | The account's username |
| password | String | The account's password |
| parentalControls | boolean | Wether parental controls are turned on for this account |
| playTimeLimitEnabled | boolean | Whether a parent has turned on a play time limit |
| playTimeLimitMinutes | int | The play time limit, in minutes |

{

"username": "turtle",

"password": "typing123",

"parentalControls": false,

"playTimeLimitEnabled": true,

"playTimeLimitMinutes": 60

}

progress.json

Stores the player's difficulty and how far they have gotten in the game, and their personal settings.

<table>
<tr>
<th>Field</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>difficulty</td>
<td>String</td>
<td>"NORMAL", "MEDIUM", or "HARDCORE"</td>
</tr>
<tr>
<td>currentLevel</td>
<td>int</td>
<td>The level the player is currently on</td>
</tr>
<tr>
<td>completedLevels</td>
<td>list of int</td>
<td>The levels the player has completed</td>
</tr>
<tr>
<td>levelHighScores</td>
<td>map of String to int</td>
<td>The player's best score on each level (level number to score)</td>
</tr>
<tr>
<td>settings</td>
<td>object</td>
<td>

The player's personal settings: 

soundEnabled (boolean) and 

musicEnabled (boolean
</td>
</tr>
</table>

{

"difficulty": "NORMAL",

"currentLevel": 4,

"completedLevels": \[1, 2, 3\],

"levelHighScores": { "1": 1250, "2": 1580, "3": 990}

"settings": {

        "soundEnabled": true, 

        "musicEnabled": true

   }

}

statistics.json

Stores the player's overall typing statistics. Accuracy is the percentage of keystrokes that were correct. Statistics for the current session are kept in memory while the game is running and are not saved.

| Field | Type | Description |
|-------|------|-------------|
| averageWpm | double | Average words per minute |
| peakWpm | double | Highest words per minute reached |
| accuracy | double | Percentage of correct keystrokes |
| errorCount | int | Total incorrect keystrokes |
| wordsTyped | int | Total words typed |
| timePlayed | int | Total time played, in seconds. |
| highestLevel | int | Highest level reached. |
| bossesDefeated | int | Number of bosses defeated |
| boostersUsed | int | Number of asteroid boosters used |

{

"averageWpm": 42.6,

"peakWpm": 58.1,

"accuracy": 94.3,

"errorCount": 480,

"wordsTyped": 1530,

"timePlayed": 2715,

"highestLevel": 4,

"bossesDefeated": 1,

"boostersUsed": 6

}

highscores.json

Stores the top 10 scores for each level. It also keeps the default developer scores, which are restored when a parent or teacher resets the table.

| Field | Type | Description |
|-------|------|-------------|
| levels | map of String to list | Top 10 entries for each level. Each entry has a username (String) and score (int) |
| defaults | map of String to list | Default developer scores, in the same format as levels. |

{

"levels": {

"1": \[\
\
       { "username": "turtle", "score": 1250 },\
\
       {"username": "dev", "score": 1000 }\
\
     \]

},

"defaults": {

"1": \[

            {"username": "dev", "score": 1000 }

      \]

   }

}

settings.json

Stores settings that apply to the whole game.

| Field | Type | Description |
|-------|------|-------------|
| parentalPassword | String | The password needed to access parental controls. |

{

```
 "parentalPassword": "teacher123"
```

}