# 1.4 Summary

This Testing Documentation concludes all Team 1’s documentation for **Meteor Strike**, which is a space-themed typing game designed to help children (ages 8 and up) increase their typing speed and accuracy while defending planets from falling asteroids, adding a fun aspect to typing. This testing document describes how the finished application is verified across 4 different testing levels: Unit Testing, Integration Testing, Validation Testing, and System Testing. Automated white-box checks of the game’s core logic are combined with manual black-box checks of the user interface and real-world system behavior, the test plan makes sure that every part of the game is tested and verified on all levels.

The [Video Demo](https://youtu.be/t7OpIqLttmI) is also included in this documentation, which demonstrates all functionality of the game in a narrated video format.

---

## Terms, Notations, and Acronyms

| Term / Notation / Acronym | Definition |
|---------------------------|------------|
| AZERTY | A keyboard layout used in French-speaking regions, tested to confirm typing mechanics of the game work on non-English keyboards. |
| CPU | Central Processing Unit. The computer's main processor, this is monitored to make sure the game runs smoothly without overloading the machine. |
| fps | Frames Per Second: how many times per second the game redraws the screen (around 60 fps looks smooth). |
| FR (e.g., FR 3, FR 80-82) | Functional Requirement: a numbered rule from our Requirements Documentation describing a specific feature the game must provide. |
| GUI | Graphical User Interface: the visual screens, buttons, text fields, and animations users interact with. |
| HP | Hit Points (or Health Points); the amount of damage a planet can take before being defeated. |
| HUD | Heads-Up Display: the on-screen status bar shown during gameplay, this includes level, score, shield bars, asteroids remaining, and power-ups. |
| IDE | Integrated Development Environment: used by developers to write, run, and test the game. |
| JDK / OpenJDK | Java Development Kit: the software package required to build and run Java programs like Meteor Strike (version 25 is used). |
| JSON | JavaScript Object Notation: a readable text file format used to save player accounts, progress, statistics, settings, and high scores all locally. |
| NFR (e.g., NFR 14, NFR 26) | Non-Functional Requirement: a numbered quality standard describing how well the game must behave, such as Windows compatibility and safe error recovery. |
| OS | Operating System: the main system software running a computer, such as Windows 10/11, macOS, or Linux. |
| px / px/s | Pixels and Pixels per Second: screen measurement units used for distances (such as blast radius powerup ability) and asteroid falling speeds. |
| README (README.md) | The project instruction file explaining how to install, build, test, and run the game. |
| UI | User Interface: everything the user sees and controls in the game, this includes the menus, forms, and keyboard shortcuts. |
| VM | Virtual Machine: a simulated computer running inside another computer, used to help test different operating systems without actually having them. |
| WPM | Words Per Minute: a measure of typing speed based on how many five-character words a player types each minute. |
| IT-01 to IT-24 | Identifiers for the 24 Integration Test cases in Section 4. |
| VT-01 to VT-27 | Identifiers for the 27 Validation Test cases in Section 5. |
| ST-01 to ST-16 | Identifiers for the 16 System Test cases in Section 6. |
| P1 to P4 | Labels for the four target test computers in Section 6. |
| → and :left_right_arrow: | Arrows showing how parts of the game connect: → means one part sends data or commands to another; :left_right_arrow: means two parts communicate both ways. |
| @BeforeEach and @TempDir | JUnit test labels that reset test objects before each test (@BeforeEach) and create a temporary folder for file tests (@TempDir) so real save data is untouched. |
| Pass (partial) | A test result meaning the steps executed passed, while specific steps noted in Remarks were left for Windows/hardware runs or checked by automated tests. |
| Automated and Manual Testing | Automated tests are run by the computer for fast, repeatable checks; manual tests are performed by a human interacting with the game screens. |
| Back End and Front End | The back end contains the hidden game rules, scoring, and saving logic; the front end contains the visual screens the user sees. |
| Black-Box Testing | Testing the game from the user's point of view: checking inputs, outputs, and requirements without looking at the internal code. |
| Bottom-Up Integration | A testing order where small core components are tested first, combined into larger parts step by step, and connected to the visual screens last. |
| Boundary-Value Analysis | Testing exact edge limits where bugs often occur, such as a 5 vs. 6-character password, shield dropping from 1 to 0, or a 10th vs. 11th high score. |
| Classpath | The built-in location where Java finds files packaged inside the game, such as the word list. |
| Code Coverage | A measurement of how much of the game's code and decision paths were executed during automated testing. |
| Driver | A helper test program (or human tester) that runs a component by supplying inputs and checking its results during integration testing. |
| Entry and Exit Criteria | The conditions needed to begin testing (entry) and the standards that must be met before the game is ready for release (exit). |
| Equivalence Partitioning | Grouping similar inputs (such as valid vs. invalid passwords, or locked vs. unlocked levels) and testing representative examples from each group. |
| Exception and Stack Trace | An exception is an error signal raised when something goes wrong; a stack trace is the technical error readout printed if an error is not handled. |
| Fixture | Controlled sample data  such as small test word lists, used so automated tests can produce the same results every time for each test that requires them. |
| GitLab and Merge Request | GitLab holds all of the team's code and documentation.  A merge request is a review step where code must pass tests before joining the main and stable version of the game. |
| Gson | A library that converts game data to JSON and from JSON save files. |
| Guard Clause | An early safety check that rejects invalid input before it can cause incorrect or unintended behavior. |
| Integration Testing | Testing how separate, already-tested parts of the game work together once connected. |
| Java and JavaFX | Java is the programming language used to build Meteor Strike. JavaFX is the graphics toolkit used to create visuals such as the window, menus, and animations. |
| Javadoc | Structured comments in the source code explaining what each part does and which requirements it supports. |
| JUnit 5 (Jupiter) | The automated testing framework used to run all 274 unit tests. |
| Maven, Maven Wrapper, and Surefire | Maven builds the game and manages all of the libraries: the Maven Wrapper (mvnw / mvnw.cmd) lets anyone run Maven without installing it: Surefire is what runs the JUnit tests. |
| Regression Test | A test added after fixing a bug to verify the fix made and make sure the bug does not come back. |
| Stub | Placeholder piece of code to simulate what a missing component would do during testing.  |
| System Testing | Testing the complete game on real computers to verify performance, stability, display scaling, saving, and Windows compatibility. |
| Traceability Matrix | A table linking every project requirement to the test cases that verify it. |
| Unit Testing | Testing each individual logic component on its own to confirm its rules and calculations work before connecting it to other parts. |
| Validation Testing | Testing the finished game through each of its real screens to make sure it satisfies every user, parent, and teacher requirement. |
| Virtual Display and xdotool | A simulated screen and an input script which is used on Linux to click buttons and type keys during early manual GUI test runs. |
| White-Box Testing | Testing designed by inspecting the internal code to run every branch, loop, and error check. |
| Planet Shield | The planet's health bars (5 bars on normal levels, unbreakable in the tutorial), each asteroid hit removes one bar, and reaching 0 ends the level. |
| Play Window | A parent or teacher-set time range of the day, where outside means a player cannot start levels. |
| Power-Ups (Boosters) | Special abilities earned from different coloured asteroids: Slow Time (key 1), Grapeshot (key 2), and Mega Blast (key 3). |
| Titan (Boss) | The final enemy at the end of each level that players defeat by typing words to throw asteroids back at it. |

