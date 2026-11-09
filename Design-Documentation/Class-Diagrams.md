---
title: Class Diagrams
---
The class diagram of our project conveys the logical structure of the various classes, interfaces and enums that will play a role in presenting, executing and documenting a user's experience with our game.

**UML Class Diagram:**

[UMLClassDiagramFinalOfTheFinal.drawio](uploads/efde460873b55f5c31dc3836d4dd8269/UMLClassDiagramFinalOfTheFinal.drawio)

![UMLClassDiagramFinalOfTheFinal.drawio.png](uploads/11c5514d362cd8deb1391b240d91befa/UMLClassDiagramFinalOfTheFinal.drawio.png){width=900 height=349}

**Textual Description of Classes and Structure:**

**Architectural Overview**

The system design intentionally strictly separates the core business logic from the graphical user interface (GUI). All JavaFX elements, Scene Builder controllers, and audio components (like MediaPlayer) are deliberately omitted from this diagram. This ensures the domain model is highly cohesive, independently testable via JUnit, and completely decoupled from view-level concerns. The architecture is logically divided into two primary domains: the Persistence/Account ecosystem and the Core Gameplay ecosystem, joined seamlessly by overarching controllers.

**Account and Data Models (`Account`, `Credentials`,`Progress`, `Statistics`)**

The user data models are designed to mirror the specified JSON file directory structure (data/players//). Rather than merging all player information into a massive "god class," the data is segregated by responsibility. `Credentials` handles authentication and encapsulates parental control constraints, such as playtime limits and toggles. AccountManager parental methods such as resetGlobalHighScores() will perform a check to see if the current account is the parental account before allowing method access. `Progress` tracks difficulty and level completion, while `Statistics` logs comprehensive typing metrics, including global averages, level-specific peak WPMs, and in-game booster usage. The `Account` class acts as an Aggregate Root that composes these three entities. This design choice allows the system to easily load and save distinct modular files via Gson while providing the rest of the application with a single, unified `Account` object to interact with.

**Persistence Layer (`DataRepository`, `JsonDataRepository`, `AccountManager`)**

To decouple the application’s logic from file I/O operations, the design implements the Repository pattern. `AccountManager` orchestrates user sessions (holding a 0..1 reference to the currently active account) and acts as the gatekeeper for administrative and parental actions—such as fetching all registered accounts, resetting passwords, or clearing statistics. It strictly depends on the `DataRepository` interface rather than concrete file logic. `JsonDataRepository` realizes this interface, hiding the complexities of the Gson library and directory management (ensureDirectoriesExist). This abstraction is a critical design decision: it ensures that GUI controllers can request account saves without knowing how JSON works, and it allows developers to easily mock the database during unit testing.

**Global State (`HighScoreBoard`, `HighScoreEntry`, `GlobalSettings`)**

Because high scores and parental settings are shared across all users (data/highscores.json and data/settings.json), they are modeled outside the `Account` aggregate. `HighScoreBoard` manages collections of `HighScoreEntry` objects (structured safely as mapped lists) for both player records and developer defaults. Crucially, the board encapsulates the logic for sorting and trimming the score lists (maintaining only the top 10), preventing the UI from having to execute business rules. While the board manages its own data reset logic, authorization to execute a global reset is cleanly left to the overarching managerial classes. `GlobalSettings` is similarly isolated to provide global access to the parental control password validation.

**Gameplay Orchestration (`GameEngine`, `WordBank`)**

The `GameEngine` operates as a Facade and primary controller for the gameplay loop, completely independent of the JavaFX animation timer. It manages the current `GameState`, orchestrates physics updates, delegates keystroke evaluations, and maintains live session tracking (monitoring correct/total keystrokes and errors for real-time WPM calculation). It also acts as the central hub for executing `PowerUp` abilities. By separating the `WordBank` into its own class, the engine is freed from the burden of parsing large text files and organizing 1,000+ words into difficulty tiers; it simply requests a string from the bank when spawning an entity.

**Game Entities (`Planet`, `Asteroid`, `Boss`, `Level`)**

The physical entities of the game are highly encapsulated to distribute responsibilities and maintain low coupling. An `Asteroid` manages its own descent speed, Y-position, and character-by-character typing completion state. The `Planet` independently tracks its own shield degradation and health. `Level` acts as a configuration template that dictates spawn rates, base speeds, and boss availability based on progression. By structuring the engine to compose these entities rather than micromanaging their internal math, adding new enemy types or global effects (like slowing time) in the future requires minimal refactoring to the `GameEngine` itself.

**Enumerations (`GameState`, `Difficulty`, `PowerUp`)**

To enforce type safety and eliminate bugs caused by hardcoded strings, state constraints are formalized using enums. `Difficulty` restricts the `Progress` and game initialization configurations to exactly NORMAL, MEDIUM or HARDCORE. `GameState` restricts the engine’s operational phase (e.g., MENU, PLAYING, PAUSED). Finally, `PowerUp` standardizes the discrete abilities a player can trigger (e.g., SLOW_TIME, MEGA_BLAST, GRAPESHOT). This design decision clarifies the permitted states and actions at compile time, ensuring GUI controllers can confidently query the engine's status to trigger the appropriate screen transitions or gameplay effects.