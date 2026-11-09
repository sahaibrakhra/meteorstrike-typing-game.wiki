---
title: Summary
---
## Summary

Design documentation encapsulates the pillars of how we will merge visual aspects with game logic and data to achieve what Meteor Strike needs to do. Currently, as depicted in our class diagram, we will modularize the game's logic into the following classes: Account and associated classes such as (Account) Statistics, (Account) Credentials, and (Account) Progress; Account Manager, which is associated with Account, that will allow parental users to access parental controls while regular users may only login, reset credentials, save progress, and create accounts; High Score Board, which is associated with high score entry, that will handle the logic of tailoring high scores; lastly, Game Engine which will handle all the in-level specific features such as spawning bosses, asteroids, powerups, and setting up the level. Visually, we've created a series of 16 Wireframe sketches that depict the Login screen, Account creation, Player Screen, Main Menu, Level Select, Tutorial, Gameplay, Pause Menu, Level Failure/Success, Scoreboard, Account Statistics, and Parental Controls. Furthermore, we've elected to use JSON file format for storing game data related to the aforementioned classes. Naturally, Gson will be employed to bridge the inefficiency of manual file conversion to JSON with fully automated conversion. For team cohesion, we've agreed to use the same development tools which are as follows: Visual Studio Code, JDK, JavaFX, SceneBuilder, JUnit 5, Javadoc, Maven, and Western Gitlab + Git. We believe all of these choices will maintain good design principles, making upscaling and updating much easier in the future.

## Technical Jargon

<table>
<tr>
<th>Terminology</th>
<th>Definition</th>
</tr>
<tr>
<td>GUI (Graphical User Interface)</td>
<td>Everything the player sees and clicks</td>
</tr>
<tr>
<td>Business Logic</td>
<td>The rules, scoring, and behaviour that decide how the game works.</td>
</tr>
<tr>
<td>Class Diagram / UML</td>
<td>A drawing of the program's components (classes) and how they connect/interact. Each "class" is a component of the program, such as an asteroid. UML is a standard set of symbols so any programmer can read the drawing--regardless of programming language.</td>
</tr>
<tr>
<td>Wireframe / mockup</td>
<td>A simple sketch of each screen.</td>
</tr>
<tr>
<td>Controller</td>
<td>Code that connects what the player does on screen to the game's behaviour.</td>
</tr>
<tr>
<td>

Decoupled \\ cohesive
</td>
<td>Decoupled means parts are independent (modular), so that changing one does not negatively impact another. Cohesive means every part is closely related to serving a purpose.</td>
</tr>
<tr>
<td>Domain Model</td>
<td>The part of the program that represents the game's real world ideas such as players, scores, and asteroids.</td>
</tr>
<tr>
<td>Aggregate Root</td>
<td>One main object that bundles several related smaller objects.</td>
</tr>
<tr>
<td>God Class</td>
<td>A consequence of poor design in which a single class does everything. Goes against decoupling and modularity which makes upscaling and maintenance hard.</td>
</tr>
<tr>
<td>Repository Pattern</td>
<td>A design approach that places a middleman between the game and its saved data, so the game doesn't need to know how or where the data is stored.</td>
</tr>
<tr>
<td>Interface</td>
<td>A series of tasks that classes utilizing will implement. It does not dictate how they will be implemented, just merely WHAT will be implemented.</td>
</tr>
<tr>
<td>Facade</td>
<td>A single class that offers a simple front door to a complicated set of behind the scenes parts.</td>
</tr>
<tr>
<td>Enumeration (Enum)</td>
<td>A list of allowed choices. Often ordered.</td>
</tr>
<tr>
<td>Compile Time</td>
<td>The moment code is translated into a runnable program. Errors are caught here before the game is playable.</td>
</tr>
<tr>
<td>Refactoring</td>
<td>reorganizing existing code to improve it without changing what it does.</td>
</tr>
<tr>
<td>Entity</td>
<td>An object in the game world such as a planet, asteroid, or boss.</td>
</tr>
<tr>
<td>Persistence Layer</td>
<td>The part of the program that saves data so it is still there after the game is closed.</td>
</tr>
<tr>
<td>File I/O (Input/output)</td>
<td>Reading data from files and writing data to them.</td>
</tr>
<tr>
<td>JSON</td>
<td>A simple text format for storing organized data in labeled fields.</td>
</tr>
<tr>
<td>Gson</td>
<td>A Google tool library that converts game data into JSON text for saving and back again when loading.</td>
</tr>
<tr>
<td>WPM (Words per minute)</td>
<td>A measure of typing speed.</td>
</tr>
<tr>
<td>JDK/Java</td>
<td>

JDK is the toolkit used to write and run Java Programs.

Java is a programming language.
</td>
</tr>
<tr>
<td>IDE (Integrate Development Environment)</td>
<td>A text editor well-integrated for programming purposes that offers extra functionality to finish the job efficiently and effectively.</td>
</tr>
<tr>
<td>JavaFX</td>
<td>A java toolkit for building the visuals of a game.</td>
</tr>
<tr>
<td>Scene Builder</td>
<td>A drag and drop tool for designing game screens without writing code. Similar to a website builder tool.</td>
</tr>
<tr>
<td>Library</td>
<td>A set of already made code that can be called upon for efficient programming.</td>
</tr>
<tr>
<td>Junit</td>
<td>A tool for writing automatic tests.</td>
</tr>
<tr>
<td>Javadoc</td>
<td>A tool that generates readable documentation from remarks written in the code.</td>
</tr>
<tr>
<td>Maven</td>
<td>A build tool which assembles all required and agreed upon programming tools so that every team member has the same programming environment.</td>
</tr>
<tr>
<td>Git (Version Control)</td>
<td>Software that tracks all edits made to code so that teammates can collaborate effectively.</td>
</tr>
<tr>
<td>AudioClip / MediaPlayer</td>
<td>Two JavaFX features for sound,</td>
</tr>
</table>

