---
title: Design Documentation/File Formats
---
## 5.1 Overview

All game data will be saved in JSON files. We chose JSON because it is easy to read, easy to debug, and matches the way data is stored in Java objects. We will use the Gson library to convert our Java objects into JSON when saving, and back into Java objects when loading. All files are stored locally in a data/ folder inside the game's directory.

## 5.2 File Layout

| File | Purpose |
|------|---------|
| data/players/\<username\>/credentials.json | Login information for one account. |
| data/players/\<username\>/progress.json | Difficulty and level progress for one account. |
| data/players/\<username\>/statistics.json | Typing statistics for one account. |
| data/highscores.json | The top 10 high score table shared by all players. |
| data/settings.json | Game-wide settings, such as parental passwords. |

Each account has its own folder with three files, so the game only needs to update the file that changed.

## 5.3 File Contents

credentials.json

Stores the account's login information

| Field | Type | Description |
|-------|------|-------------|
| username | String  | The account's username |
| password | String | The account's password |
| parentalControls | boolean | Wether parental controls are turned on for this account |

###### {

###### "username": "turtle",

###### "password": "typing123",

###### "parentalControls": false

###### }

progress.json

Stores the player's difficulty and how far they have gotten in the game.

| Field | Type | Description |
|-------|------|-------------|
| difficulty | String | "NORMAL" or "HARDCORE" |
| currentLevel | int | The level the player is currently on |
| completedLevels | list of int | The levels the player has completed |
| levelHighScores | map of String to int | The player's best score on each level (level number to score) |

###### {

###### "difficulty": "NORMAL",

###### "currentLevel": 4,

###### "completedLevels": \[1, 2, 3\],

###### "levelHighScores": { "1": 1250, "2": 1580, "3": 990}

###### }

statistics.json

Stores the player's overall typing statistics. Accuracy is the percentage of keystrokes that were correct.

| Field | Type | Description |
|-------|------|-------------|
| averageWpm | double | Average words per minute |
| peakWpm | double | Highest words per minute reached |
| accuracy  | double | Percentage of correct keystrokes |
| errorCount | int | Total incorrect keystrokes |
| wordsTyped | int | Total words typed |
| timePlayed | int | Total time played, in seconds.  |
| highestLevel | int | Highest level reached. |
| bossesDefeated | int | Number of bosses defeated |

###### {

###### "averageWpm": 42.6,

###### "peakWpm": 58.1,

###### "accuracy": 94.3, 

###### "errorCount": 480,

###### "wordsTyped": 1530, 

###### "timePlayed": 2715, 

###### "highestLevel": 4, 

###### "bossesDefeated": 1

###### }

highscores.json

Stores the top 10 scores for each level. It also keeps the default developer scores, which are restored when a parent or teacher resets the table.

| Field | Type | Description |
|-------|------|-------------|
| levels | map of String to list  | Top 10 entries for each level. Each entry has a username (String) and score (int) |
| defaults | map of String to list  | Default developer scores, in the same format as levels. |

{

   "levels": { 

    "1": \[

        { "username": "turtle", "score": 1250 },

        {"username": "dev", "score": 1000 }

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

| Field | Type  | Description |
|-------|-------|-------------|
| parentalPassword | String | The password needed to access parental controls. |

{

     "parentalPassword": "teacher123"

}