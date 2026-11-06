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
| data/highscores.json | The top 10 high score table shared by all players.  |
| data/settings.json | Game-wide settings, such as parental passwords. |

Each account has its own folder with three files, so the game only needs to update the file that changed. 