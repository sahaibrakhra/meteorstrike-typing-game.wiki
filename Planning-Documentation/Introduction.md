---
title: Introduction
---
# **Overview:**

Typing itself is a valuable skill, and it can be improved by frequent practice. Typing is the core interaction of the game, and the game gives meaningful feedback and gets harder as the player improves. It also has a GUI, and we apply software engineering practices while building it. This project builds a typing game that has replayability, progression, feedback, and goals, which makes practice feel like play.

Our project creates a typing game with space and a planet as its theme. The core gameplay mechanic requires the player to type words shown on an asteroid before it reaches the planet, to prevent the asteroid from hitting the planet. If it's not typed in time, the planet (each level has its own planet and stage) will take damage (lose a shield bar). By typing longer words, the player will get a higher score, and incorrect key input loses points. During each input the game will give corresponding interactive feedback (e.g., each character highlighting as it is typed, an explosion when an asteroid is destroyed, and a flash on the planet when it is hit) to keep the player engaged. All words are drawn from a word bank, which has at least 1000 words grouped into difficulty tiers by length and complexity. Our application has a main menu, high scores and other screens, built with Java Swing.

As the game progresses, once the player has "cleared" the current level, the game will unlock the next level, with a different game stage and planet on screen so the game doesn't get repetitive. Also, there will be boss fights and power-ups for the player to get, to make the game more fun. The game consists of at least three levels. Each level is cleared by destroying enough asteroids without losing all shield bars, and each level has harder words and faster asteroids than the one before. Within each level, asteroids fall faster and spawn more often as the player destroys more of them. During the boss fight, typing a word redirects the asteroid to damage the boss instead of destroying it.

Outside of the gameplay, the player can create an account and view their in-game statistics, including stats like WPM (words per minute) and points earned for each stage. Such statistics are meant to encourage the player to self-improve and get a better score, balancing fun and learning. Each account’s progress and statistics are saved locally. An account can have a protected parent/teacher interface for managing it. A tutorial is provided in the game, to explain the game to the player.

# **Objectives:**

## **Game objectives:**

* Type fast enough to break the falling asteroid before it hits the planet, the purpose of the player is to protect the planet’s shield, clear levels and beat bosses.
* Players can track their progress through statistics and high scores, which motivates them to beat their previous results.
* The typing goal gets harder (harder words, faster and more frequent asteroids, new levels) as the game progresses. In the meantime, power-ups and boss fights are introduced to keep the player engaged without feeling that the game is repeating itself.
* The game also aims to suit different kinds of players. It has a tutorial for new players, two difficulty settings (normal and hardcore), and parental controls for younger players.

## **Project objectives:**

* A game with a GUI that meets all the specification requirements, plus the extra features our team chose to add. We also want the game to feel polished, not just functional.
* Applying the software engineering practices we learn from lectures across requirements, design, implementation, and testing, so the game is built in an organized way.
* Working as a team by meeting regularly, coordinating with each other, reviewing each other's work, and integrating our different ideas into one consistent game. Each member should contribute a meaningful amount of work, and we want to meet every milestone with time left for review.
* We aim to produce documentation and testing that make the game easy to understand and show that it works as intended.

# **Reference:**

CS2212 [Project specification](https://westernu.brightspace.com/d2l/le/lessons/201453/topics/3932882)