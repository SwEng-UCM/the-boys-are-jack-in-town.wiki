## Sprint Duration
**2025/04/22 - 2025/05/06**
---
This document includes reports for **Sprint Planning, Sprint Review, and Sprint Retrospective**.  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/134  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/132  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/131  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/102  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/79  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/130  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/141
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/161



### User Story 1 - As a player, I want to be able to play as the dealer  
Description: Allows players to take on the role of the dealer and experience gameplay from the dealer’s perspective.  
Estimated Effort: 3 hours  
Acceptance Criteria:
* Player-dealer actions are clearly labeled.
* Dealer logic is correctly implemented for the player.
* Wins/losses are tracked and displayed visually.

### User Story 2 - As a player, I want to save/load the game  
Description: Implements save and load functionality allowing users to resume their sessions.   
Estimated Effort: 2 hours  
Acceptance Criteria:
* Players can save progress at any time.
* Game state is restored exactly on load.
* Game behaves normally after load.

### User Story 3 - As a player I want to be able to undo my last move  
Description: Adds a feature to reverse the most recent player action to improve flexibility.  
Estimated Effort: 2 hours  
Acceptance Criteria:
* Player can undo one move per turn.
* Game state is rolled back correctly.
* Undo does not cause inconsistencies.

### User Story 4 - As a player, I want to hear sound effects during the game
Description: Enhances player experience by playing sound effects during events like card draw, wins, losses, etc.  
Estimated Effort: 1 hours  
Acceptance Criteria:
* Sounds are triggered for key actions.
* No audio bugs or overlaps occur.
* Sound can be muted via settings.

### User Story 5 - Save / Load with new Main  
Description: Refactors the save/load logic to integrate with the redesigned Main game structure.   
Estimated Effort: 2 hours  
Acceptance Criteria:
* Works with updated UI layout.
* No regression in save/load behavior.

### User Story 6 - As a developer, I want to create a new UI window for the achievements.  
Description: Adds a dedicated window to view unlocked achievements and player progress.  
Estimated Effort: 2 hours  
Acceptance Criteria:
* Window lists achievements clearly.
* Unlocked/locked status is visually distinct.
* UI integrates smoothly with main menu/game.

### User Story 7 - As a player, I want to be able to play with friends using Java Sockets.
Description:
Implements a multiplayer mode where multiple players can connect to a host and play Blackjack together over a local network or the internet using Java Socket programming. The game state is managed by the host/server, and all connected clients receive synchronized updates.
Estimated Effort: 8–12 hours
Acceptance Criteria:
* Server can be started by the host player.
* Other players can join using the server’s IP address and port.
* Game state is synchronized across all clients (e.g., card draws, bets, turns).
* Player actions (Hit, Stand, Bet, etc.) are sent from client to server and processed correctly.
* Clients receive game updates and UI reflects the current state in real-time.
* Error handling for disconnects, timeouts, and invalid packets is in place.
* Multiplayer option is accessible from the main menu.
* Only the host starts the game when all players are ready.

### User Story 8 - As a Developer, I want to create UML diagrams for our project's documentation.
Description:
Creating UML class, activity and sequence diagrams for the final project architecture, a selection of user stories and the design patterns used in the development of the project.
Estimated Effort: 2-3 hours
Acceptance Criteria:
* UML Class diagrams for MVC architecture.
* UML Activity and Class diagrams for a number of User Stories.
* UML Class diagram for final project.

### User Story 9 - As a Developer, I want to fix more bugs!
Description:
This bug fixing branch inluded assisting in the refactoring of the GUI class into 3 subclasses to clean up the BlackJackGui file, taking it from 1000+ lines of code to ~500. There were also some language bugs fixed and the load game cancel button retuning players to the menu instead of exiting the game.
Estimated Effort: 2-3 hours
Acceptance Criteria:
* Comprehensive and functioning refactoring of the BlackJackGui class into sublasses.
* Fully translated Strings throughout the game.
* Load game cancel button returning menu.


## **Sprint Review**

**Progress on User Stories**  
* Save/load functionality was refactored and works with the new Main class structure.
* Undo feature implemented successfully, allowing single-step rollbacks.
* Sound effects were added for actions like wins, losses, and card draws.
* A new Achievements window was built and connected to the game UI.
* Improved visual design of the Achievements window (badges, animations).


**Challenges & Resolutions**  
* Undo Logic Complexity: Rolling back game state without breaking the logic proved challenging. We solved it by saving deep copies of the state before each move.
* Audio Syncing: Sound effects had to be carefully timed to avoid overlap and jitter. We resolved this with an audio manager.
* UI Integration with Save/Load: Updating the Main class required decoupling logic from UI elements. This was handled through controller refactoring.

**Pending Tasks & Future Improvements**  
* Finalise network multiplayer implementation.
* Finish the Final Team Document.
* Refactor every instance of the code to adhere to MVC principles.
---

## Sprint Retrospective
### What went well in this sprint? (Successes)
* Clear task ownership: Each member took clear responsibility for their assigned user stories, which helped reduce confusion and overlapping work.
* Code quality and reviews: We saw more frequent use of pull request reviews and constructive comments, which helped us catch bugs early.

### What went wrong in this sprint? (Challenges)  
* Limited engagement outside meetings: A few members didn’t contribute as much outside of class, which made collaboration harder at times.

## About daily meetings..
 We held short daily meetings to check progress, share blockers, and plan the day. They helped us stay organized and on track throughout the sprint.  
