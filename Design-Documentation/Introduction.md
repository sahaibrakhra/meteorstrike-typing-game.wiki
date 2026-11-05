---
title: Introduction
---
# **Overview:**

This document is the design documentation for Team 1’s group project, named Meteor Strike, which is a space-themed typing game made for children of ages 8 and above, who want to get better at typing. The problem is that most typing practice gets repetitive and boring pretty quickly, especially for kids. Meteor Strike plans to fix this by turning typing practice into a game. The player defends a planet from falling asteroids by typing the word on each one before it reaches the planet and strikes it. As the player gets better and moves through the levels, the words get harder and the asteroids get faster. The player can earn power-ups, will have points tracked, and typing statistics will be tracked that shows their progress overtime. The game will also support multiple player accounts and will have a password-protected area where only a parent or teacher can enter, in which they can keep track of a player’s progress and change specific settings for them.

Our planning documentation described the problem and what our game idea is, and our requirements documentation described everything that the game needs to do. This design document will further add on to the previous two and will focus on how we plan to build it. The goal is to turn the requirements into a design that will be clear enough for us to start on the implementation.

Throughout the document, the goal is to keep logic separate from the GUI so our implementation will be easier to test.

The rest of the document is organized in this way:

* The Class Diagrams: Presents our UML class diagram of the game's core logic.
* User Interface Mockup/Wireframe: Shows what each screen of the game will look like and how a player will move from one screen to another
* File formats: Explains how the game will save data locally, this includes what gets stored and how the files are laid out.
* Development Environment: This describes the IDE, tools, and libraries our team will use, and how they fit all of the requirements.
* Summary: Wraps up the document and includes a table that explains terms and acronyms we used in plain language.

# **References:**

CS2212 [Project specification](https://westernu.brightspace.com/d2l/le/lessons/201453/topics/3932882)

Team 1 [Planning Documentation](https://gitlab.sci.uwo.ca/courses/2026/09/COMPSCI2212/group01/-/wikis/Planning-Documentation/Main-Page?redirected_from=Planning-Documentation)

Team 1 [Requirements Documentation](https://gitlab.sci.uwo.ca/courses/2026/09/COMPSCI2212/group01/-/wikis/Requirements-Documentation/Main-Page)

CS2212 [Design Documentation](https://westernu.brightspace.com/d2l/lms/dropbox/user/folder_submit_files.d2l?db=124292&grpid=219419&isprv=0&bp=0&ou=201453)