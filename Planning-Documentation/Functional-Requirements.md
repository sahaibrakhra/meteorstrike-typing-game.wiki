---
title: Planning Documentation/Functional Requirements
---
| ID | Requirement | Spec Ref |
|----|-------------|----------|
| FR-1 | The game shall display a word on each asteroid and destroy the asteroid when the player types its word correctly. | 3.1.1.1 |
| FR-2 | The game shall move asteroids downward from the top of the screen toward the planet at the bottom | 3.1.1.2 |
| FR-3 | If an asteroid reaches the planet before its word is typed, the game shall remove the asteroid and reduce the player's shield by one bar | 3.1.1.2, 3.1.1.7 |
| FR-4 | The game shall increase asteroid fall speed and spawn rate as the player destroys more asteroids within a level. | 3.1.1.4 |
| FR-5   | The game shall draw words from a word bank of at least 200 words, grouped into difficulty tiers by length and complexity. | 3.1.1.3 |
| FR-6 | The game shall not repeat a word until at least 20 other words have been shown. | 3.1.1.3 |
| FR-7 | The game shall provide at least three levels, each using harder word tiers and faster asteroids than the one before. | 3.1.1.4 |
| FR-8 | The game shall mark a level complete when the player destroys 20 asteroids without losing all shield bars. | 3.1.1.4 |
| FR-9 | The game shall provide at least two powerups (e.g. Slow Time, which slows all asteroids for 5 seconds, and Nuke, which destroys every asteroid on screen). | 3.1.1.5 |
| FR-10     | The game shall spawn special powerup asteroids at random, which grant their powerup when the player types their word. | 3.1.1.5 |
| FR-11 | The game shall award points for each destroyed asteroid based on the word's length. | 3.1.1.6 |
| FR-12  | The game shall deduct 5 points for each incorrect keystroke.  | 3.1.1.6, 3.1.1.7 |
| FR-13 | The game shall end the level and show a Game Over screen when the shield reaches zero bars, and the player must restart the level to continue. | 3.1.1.7 |

