---
title: Non-Functional Requirements
---
<table>
<tr>
<th>NFR ID</th>
<th>Quality Attribute</th>
<th>Requirement</th>
<th>Verification method</th>
<th>Priority</th>
</tr>
<tr>
<td>1</td>
<td>Compatibility</td>
<td>The application shall be developed in Java 25</td>
<td>

**Automated**: Compile the application with JDK 25.
</td>
<td>Highest</td>
</tr>
<tr>
<td>2</td>
<td>Maintainability</td>
<td>The codebase shall follow an object-oriented design and make use of classes, and object relationships where appropriate.</td>
<td>

**Manual**: Check the design and code for classes and relationships with an OOP design checklist.
</td>
<td>High</td>
</tr>
<tr>
<td>3</td>
<td>Safety</td>
<td>All text, graphics, animations, sounds, words, and other content shall be appropriate for players of age 8 and older.</td>
<td>

**Manual**: Review all text, graphics, animations, sounds, and words with an age 8+ checklist.
</td>
<td>Highest</td>
</tr>
<tr>
<td>4</td>
<td>Usability</td>
<td>Java Swing GUI shall use clear labels, intuitive navigations, consistent controls, and a visual design that is easy to use for the intended players.</td>
<td>

**Manual**: Each developer should complete key tasks and record whether labels, controls, and navigation are clear.
</td>
<td>Highest</td>
</tr>
<tr>
<td>5</td>
<td>Privacy</td>
<td>All account data, player progress, statistics, high scores, settings, and parental-control information shall be stored locally in JSON files with no internet connection.</td>
<td>

**Manual**: Disconnect from the internal, save and reload the data, check the local JSON files, and confirm game works without an internet connection.
</td>
<td>High</td>
</tr>
<tr>
<td>6</td>
<td>Installability</td>
<td>All third-party libraries used shall be freely available, easy to obtain/install, and documented in the project's setup/run instructions.</td>
<td>

**Manual**: Check all the dependencies are freely available and follow the setup instructions on a clean development environment.
</td>
<td>High</td>
</tr>
<tr>
<td>7</td>
<td>Maintainability</td>
<td>All project source code and associated files shall be stored and maintained in the team's western provided gitlab repository throughout the development process.</td>
<td>

**Manual**: Review the gitlab repo and commit history for the app's source files.
</td>
<td>High</td>
</tr>
<tr>
<td>8</td>
<td>Maintainability</td>
<td>All project diagrams and design documentation shall be created and updated using the team's wiki.</td>
<td>

**Manual**: Check that project diagrams and design documents are on the GitLab wiki and review the update history.
</td>
<td>Medium</td>
</tr>
<tr>
<td>9</td>
<td>Traceability</td>
<td>Development tasks, bugs, feature work, and other project issues shall be tracked and updated using GitLab throughout development.</td>
<td>

**Manual**: Review GitLab issues to confirm tasks, bugs, and feature work are all tracked and updated.
</td>
<td>Medium</td>
</tr>
<tr>
<td>10</td>
<td>Maintainability</td>
<td>The application shall include a purpose/author header in every source file and Javadoc comments for every function/method, GUI Builder-generated code requires no comments if the tool is cited, and AI-generated functions or methods must include Javadoc comments and cite the AI tool used.</td>
<td>

**Manual:** Check source-file headers, method comments, and citations for GUI Builder or AI-generated code.
</td>
<td>Medium</td>
</tr>
<tr>
<td>11</td>
<td>Testability</td>
<td>Majority of non-GUI business logic shall be tested with a sufficient number of JUnit 5 tests, and any code that can only be tested with GUI actions/events requires no unit testing.</td>
<td>

**Automatic:** Run the JUnit 5 suite/

**Manual**: Review a coverage report for non-GUI business logic, and decide what "majority" means so the result has a benchmark it needs to pass.
</td>
<td>High</td>
</tr>
<tr>
<td>12</td>
<td>Maintainability</td>
<td>All developers shall follow the same coding conventions and styles, and shall remain consistent throughout all files of the application.</td>
<td>

**Automatic**: Run the team's agreed formatter or style checker.

**Manual**: Review the code for consistency.
</td>
<td>High</td>
</tr>
<tr>
<td>13</td>
<td>Compatibility</td>
<td>The finished application must compile and run on windows 11 with a standard Java 25, with all team members able to compile/run from a development environment they have access to, using the team-agreed development environment and tools.</td>
<td>

**Manual**: Have each team member compile and run the game on Windows 11 with Java 25 using the agreed development environment.
</td>
<td>Highest</td>
</tr>
<tr>
<td>14</td>
<td>Security</td>
<td>The application shall create, modify, and delete files within its own directory but not be able to touch files and directories outside of the directory it was installed in.</td>
<td>

**Manual:** Attempt file operations outside the installation directory and confirm they are blocked.
</td>
<td>High</td>
</tr>
<tr>
<td>15</td>
<td>Usability</td>
<td>For every user action, the application shall produce a response according to input, and failed/invalid actions will display a clear and professional error message.</td>
<td>

**Manual:** Follow a checklist of possible user actions, which include invalid actions, and confirm each produce the correct feedback/error message.
</td>
<td>High</td>
</tr>
<tr>
<td>16</td>
<td>Efficiency</td>
<td>The size of the project as a whole shall not exceed 500 MB limit.</td>
<td>

**Automatic/Manual:** Check whether project size is below 500 MB, verify before release.
</td>
<td>Low</td>
</tr>
<tr>
<td>17</td>
<td>Performance</td>
<td>The application shall run efficiently, avoiding unnecessary resource usage and will remain responsive with no lag or freezes during gameplay, animations, powerups, and throughout the rest of the application.</td>
<td>

**Manual/Automated**: Run game tests and record responsiveness and resource use. Define what the acceptable limits before testing so "no lag" can be tested against a specific threshold.
</td>
<td>Highest</td>
</tr>
<tr>
<td>18</td>
<td>Accessibility</td>
<td>The application shall support keyboard and mouse navigation where possible, use a logical tab order for UI elements, and use colors and contrast that support readability and color-vision accessibility.</td>
<td>

**Manual:** Test keyboard and mouse navigation and tab order, and inspect readability.

**Automatic**: Use contract-checking tools.
</td>
<td>High</td>
</tr>
<tr>
<td>19</td>
<td>Maintainability</td>
<td>Application code shall be as reusable as possible, shall be organized into reusable components, and structured so that every part of the application can be modified without affecting unrelated code, making maintenance and updates manageable.</td>
<td>

**Manual:** Review each component for reuse. Change one component and check if unrelated features still work.
</td>
<td>High</td>
</tr>
<tr>
<td>20</td>
<td>Language</td>
<td>All game content, interface, documentations, comments, and team communication shall be written clearly in English.</td>
<td>

**Manual:** Review all game content, interface, documentations, and comments and ensure clear english.
</td>
<td>High</td>
</tr>
<tr>
<td>21</td>
<td>Software quality</td>
<td>The application shall use sound software engineering principles taught in CS2212.</td>
<td>

**Manual:** Check all design and implementation against a checklist of the course's software engineering principles.
</td>
<td>High</td>
</tr>
<tr>
<td>22</td>
<td>Usability</td>
<td>All parts of the application must be clearly readable and identifiable, even against the game background throughout gameplay.</td>
<td>

**Manual:** Check all parts of the game to be readable across different gameplay states and backgrounds.
</td>
<td>Highest</td>
</tr>
<tr>
<td>23</td>
<td>Usability</td>
<td>All application interface shall remain consistent in every page. Buttons, controls, and UI placement/appearance will be consistent in appearance, and behavior across screens.</td>
<td>

**Manual:** Compare each screen within the game against a consistency checklist for button appearance, placement, controls, and behaviors.
</td>
<td>High</td>
</tr>
<tr>
<td>24</td>
<td>Security</td>
<td>The application must not give any permissions for one player to modify another player's account or statistics, and saving progress on one account must not modify any other account.</td>
<td>

**Manual:** Create two test accounts and attempt to modify one account from the other, ensure the saved data remains isolated.
</td>
<td>High</td>
</tr>
<tr>
<td>25</td>
<td>Usability</td>
<td>The application shall design instructions, error messages, labels, and tutorial content with the primary audience of users aged 8 and above in mind.</td>
<td>

**Manual:** Review instructions, errors, and labels for age 8+ readability against a readability check.
</td>
<td>High</td>
</tr>
<tr>
<td>26</td>
<td>Reliability</td>
<td>Application errors shall not terminate/close the application and should give the player a way to return to the appropriate screen.</td>
<td>

**Automatic/Manual:** Trigger the expected errors and confirm the application stays open and provides a way back to the appropriate screen.
</td>
<td>High</td>
</tr>
<tr>
<td>27</td>
<td>Usability</td>
<td>The application shall warn players trying to use destructive actions such as erasing or resetting user information/statistics, and will display a prompt that will require confirmation for proposed action.</td>
<td>

**Automatic/Manual:** Start a destructive action, verify a confirmation appears, cancel and confirm data is unchanged, and then confirm the action and verify only the intended data changed.
</td>
<td>Medium</td>
</tr>
</table>

