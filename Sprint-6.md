## Sprint Duration
**2025/04/22 - 2025/05/06**
---
This document includes reports for **Sprint Planning, Sprint Review, and Sprint Retrospective**.  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/107  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/176  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/166  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/106  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/143  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/150  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/175  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/174  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/177  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/142  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/144  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/163  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/141  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/173  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/131   

### User Story – As the Scrum Master, I want to create a LICENSE for the project  
Description: Adds a LICENSE file to define legal usage and distribution terms for the open-source project.  
Estimated Effort: 0.5 hours  
Acceptance Criteria:
* LICENSE file created and committed to root directory.
* Correct license type selected (e.g., MIT).
* Contributors and rights clearly defined.

### User Story – As a player I want to be able to undo my last hit or stand move using the Command Design Pattern  
Description: Adds undo functionality for gameplay actions (Hit/Stand) using the Command design pattern.  
Estimated Effort: 3 hours    
Acceptance Criteria:
* Hit and Stand actions are encapsulated as commands.
* Commands can be undone with a single-step rollback.
* Game state restores accurately and consistently.

### User Story – As a developer, I want to create Sequence Diagrams based on my main user stories  
Description: roduces sequence diagrams for selected user stories to show object interactions.
Estimated Effort: 3 hours   
Acceptance Criteria:
* Diagrams reflect implemented functionality.
* Each diagram follows proper UML conventions.
* Diagrams included in final project documentation.

### User Story – As a developer, I want to create UML diagrams for our project's documentation  
Description: Adds class, activity, and sequence diagrams for architectural clarity.
Estimated Effort: 3 hours  
Acceptance Criteria:
* UML class diagrams represent MVC structure.
* Activity diagrams illustrate key user flows.
* Diagrams are complete and embedded in final documents.

### User Story – As a developer, I want to add Javadocs to every class  
Description: Documents the codebase using JavaDoc to improve clarity and maintainability.  
Estimated Effort: 2–3 hours  
Acceptance Criteria:
* All public classes and methods are documented.
* JavaDoc syntax is correct and complete.
* Documentation included in generated site/docs.

### User Story – As a player, I want badges to visually update from grey to colorful when unlocked, so that I can feel rewarded for achievements  
Description: Adds visual feedback for achievement progress via dynamic badge visuals.  
Estimated Effort: 1.5 hours  
Acceptance Criteria:
* Locked badges display in grey.
* Unlocked badges show in color.
* Transition occurs instantly upon achievement.


### User Story – As a developer I want to fix the language bugs  
Description: Fixes bugs related to internationalization and untranslated text.  
Estimated Effort: 1 hour  
Acceptance Criteria:
* All in-game strings properly translated.
* Language persists across game sessions.
* No missing or incorrect text in selected language.

### User Story – As a developer, I want to make it so that the GUI bug in the menu is resolved  
Description: Fixes the issue where canceling or navigating from the menu caused instability or crashes.  
Estimated Effort: 1 hour  
Acceptance Criteria:
* Cancel button returns to menu screen reliably.
* No crashes or freeze on GUI transitions.
* Bug is reproducible and fixed in test cases.


### User Story – As a player, I want to undo my last betting or gameplay action, so that I can recover from mistakes and improve strategy  
Description: Adds undo for betting decisions in addition to gameplay actions.  
Estimated Effort: 3 hours  
Acceptance Criteria:
* Bet amount and confirmation can be undone.
* GUI and game state update correctly after undo.
* Undo stack maintains action history.


### User Story – As the scrum master, I want to create and continuously modify the main README.md and USERMANUAL.md files  
Description: Maintains key documentation files for developers and users throughout the project.  
Estimated Effort: 2 hours  
Acceptance Criteria:
* README.md includes project overview and setup.
* USERMANUAL.md covers controls, settings, and features.
* Files updated alongside feature changes.


### User Story – As a developer, I want to refactor the GameState class to adhere to MVC principles  
Description: Refactors the GameState model to remove GUI and logic handling.  
Estimated Effort: 2 hours  
Acceptance Criteria:
* GameState holds only data, no UI logic.
* Controllers update and access GameState.
* Changes validated by testing.

### User Story – As a developer, I want to fix even more bugs!  
Description: Ongoing bug fixes including GUI refactor, translation issues, and gameplay flow improvements.  
Estimated Effort: 2 hours  
Acceptance Criteria:
* GUI split into logical subclasses.
* Cancel buttons return to menu properly.
* Game runs smoothly in all scenarios.

### User Story – As a user, I want to be able to play multiplayer with friends using Java sockets  
Description: Implements server-client architecture for multiplayer Blackjack sessions.  
Estimated Effort: 8–12 hours  
Acceptance Criteria:
* Host can launch game server.
* Clients connect using IP/port.
* Actions sync across clients.
* Game state updates in real time.

### User Story – As a developer, I want to refactor the code to adhere MVC principles for the final submission  
Description: Finalizes architectural cleanup to meet Model-View-Controller design standards.  
Estimated Effort: 3 hours  
Acceptance Criteria:
* Views do not contain logic.
* Controllers manage flow.
* Models manage state only.


### User Story – As developers, we want to organise everything that will have to be done by the end of the term for our final submission  
Description: Compiles and maintains a task list to track and manage final deliverables.  
Estimated Effort: 1 hour  
Acceptance Criteria:
* Final checklist includes all pending features/docs.
* Responsibilities are assigned.
* Progress is reviewed regularly.


## **Sprint Review**

**Progress on User Stories**  
- LICENSE created for the project repository.
- Undo feature implemented using the Command Pattern for moves and bets.
- Sequence Diagrams and UML Diagrams created for key user stories and design patterns.
- Full JavaDoc coverage across all classes.
- Visual badge system implemented and animated.
- Language translation bugs fixed.
- GUI menu navigation bug resolved.
- GameState refactored to comply with MVC.
- README.md and USERMANUAL.md actively maintained and updated.
- Initial multiplayer functionality using Java sockets (server/client setup) underway.
- Major refactor of the GUI to enforce modular MVC architecture.

**Challenges & Resolutions**  
- **Undo Functionality**: Managing full state rollback required deep copies and a hybrid use of the Command and Memento Patterns.
- **Code Refactoring Conflicts**: Merge conflicts arose from simultaneous MVC refactoring and multiplayer implementation. Frequent branching and pull requests resolved this.
- **Uneven Participation**: 
  -  **One team member made zero contributions until the final day of the sprint.**
  - This placed an unfair burden on the remaining members and compromised velocity and morale.

---

## Sprint Retrospective
### What went well in this sprint? (Successes)
The sprint featured a strong push toward final project completion, with high-quality work completed across functionality, architecture, and documentation. Most of the user stories were successfully implemented and tested.  

### What went wrong in this sprint? (Challenges)  
- **Team imbalance**: 
  - One member was **entirely absent** from development until the final day. 
- This led to missed opportunities for collaboration, lack of review time, and higher pressure on the active team members.
- Last-minute work introduced unnecessary risk and delays.
* Limited engagement outside meetings: A few members didn’t contribute as much outside of class, which made collaboration harder at times.

## About daily meetings..
 We held short daily meetings to check progress, share blockers, and plan the day. They helped us stay organized and on track throughout the sprint.  
