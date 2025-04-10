## Sprint Duration
**2025/03/18 - 2025/04/01**
---
This document includes reports for **Sprint Planning, Sprint Review, and Sprint Retrospective**.  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/78  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/104  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/84  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/96  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/80  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/126  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/101  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/75  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/105  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/82  



### User Story 1 -  As a user, I want to be able to play multiplayer at the same computer.  
Description: As a user, I want the ability to play multiplayer with friends using a single computer to allow for local shared gameplay. 
Estimated Effort: 10 hours  
Acceptance Criteria:
* Multiple players can take turns on the same machine.
* Each player can place bets and play cards during their turn.
* The game keeps track of player balances and actions separately.

### User Story 2 - As a user, I want the GUI to be bigger and easier to use.
Description: As a user, I want a larger and more user-friendly interface to improve gameplay accessibility and clarity.  
Estimated Effort: 1 hours  
Acceptance Criteria:
* Fonts and buttons are resized for better visibility.
* UI layout is adjusted to reduce clutter.
* All core features remain accessible in the updated design.

### User Story 3 - As a developer, I don’t want the special card text to overwrite the game text.  
Description: As a developer, I want to fix a bug where special card messages overwrite other game text, so that game messages remain readable.   
Estimated Effort: 1 hours  
Acceptance Criteria:
* Special card messages are displayed without interfering with existing game messages.
* Text areas dynamically manage or stack messages properly.
* Game log readability is maintained throughout gameplay.

### User Story 4 - As a developer, I want to ensure that the game correctly resets bets after each round and ends the game when a player or dealer runs out of money.    
Description: As a developer, I want to improve game logic so that bets reset after each round and the game ends appropriately when a participant has no money.   
Estimated Effort: 1 hours  
Acceptance Criteria:
* Bets from the previous round do not persist into the next round.
* Player and dealer balances are accurately checked after each round.
* The game ends and displays a message when a player or dealer runs out of funds.

### User Story 5 - As a player I want to pause the game when I need a break or get interrupted.   
Description: Players should be able to pause the game at any time during a round and resume without losing progress.  
Estimated Effort: 1 hours  
Acceptance Criteria:
* A clearly visible pause button is available during gameplay.
* Pausing freezes all game state (no card dealing or player action possible).
* Resuming restores the game exactly where it left off.
* Pausing and resuming does not affect bet amounts or game logic.

### User Story 6 - As a player, I want to have settings to pause the game, exit the game, and stop the music.  
Description: Players should be able to access the pause menu during the game that allows them to pause the game, exit to the main menu, and toggle background music on or off.  
Estimated Effort: 2 hours  
Acceptance Criteria:
* A pause button is visible during gameplay.
* The pause button opens a menu with options to resume, exit, or mute music.
* Music toggle works without disrupting game flow.
* Exiting the game properly returns to the main menu or exits the application.

### User Story 7 - As a player, I want to be able to play as the dealer.  
Description: Players can optionally take the role of the dealer, allowing them to experience the game from the dealer’s perspective, including managing house rules and drawing cards based on dealer logic.   
Estimated Effort: 3 hours   
Acceptance Criteria:
* Player-dealer actions are clearly labeled and displayed on screen.
* Dealer winnings/losses are tracked and updated visually.

### User Story 8 - As a user, I want the betting system to be in a different place so it is easier to use.  
Description: The current betting controls are difficult to access or see clearly. Move and redesign the betting UI to be more intuitive and visually accessible for all players.       
Estimated Effort: 1 hours   
Acceptance Criteria:
* Betting panel is relocated to a more prominent and logical part of the screen.
* The bet input, confirmation button, and balance display are grouped and styled for clarity.
* Players can enter, confirm, and view bets without confusion.
* The new layout works on the new screen resolution.

### User Story 9 - As a player, I would like to see nicer backgrounds and hear some songs.   
Description: Enhance the game’s visual and audio appeal by improving background visuals and adding relaxing or thematic background music.        
Estimated Effort: 2 hours   
Acceptance Criteria:
* Background image is replaced with a high-resolution, visually pleasing design.
* Background music plays automatically and loops during gameplay.
* Music volume can be adjusted or muted via settings.
* Background and music changes do not affect game performance.

---


## **Sprint Review**

**Progress on User Stories**  
This sprint focused heavily on the foundation for local multiplayer, making it a technically demanding sprint. Despite reduced overall output compared to previous sprints, the team completed essential user-facing features. We successfully addressed BIG BIG user interface improvements, core game logic enhancements, and audio/visual feedback.    
We began the initial design for the multiplayer feature early in the sprint. However, during development, the instructor introduced new mandatory requirements, which shifted our priorities temporarily. Despite this, we successfully implemented the multiplayer feature and is waiting for testing using Java sockets. The local multiplayer feature is now fully functional and marks a major technical milestone.  
Several smaller stories were also completed:
* Improved GUI: Interface elements were enlarged, decluttered, and repositioned for better usability.
* We fixed a bug where special card text would overwrite game text, improving the overall user experience.
* The game now correctly resets bets after each round and ends when a player or the dealer runs out of money.
* Pause System: Added a pause button with menu options (Resume, Exit, Mute Music).
* Visual/Audio Enhancements: Background visuals improved; music now plays with volume control.

**Challenges & Resolutions**  
* **Time-Consuming Multiplayer Work** – The multiplayer system required significant planning, testing, and iteration. Although it slowed other developments, it lays the foundation for a better gaming experience moving forward.
* **Mid-Sprint Requirement Changes** – Teacher-imposed requirements disrupted initial plans, but the team adapted quickly.
* **Lower Overall Output** – A bit less was accomplished than in the previous sprints due to the heavy focus on backend multiplayer logic.

**Pending Tasks & Future Improvements**  
* Enable network multiplayer via sockets (in testing phase).
* Begin to refactor code adhering to MVC principles.
* Begin to implement all the new functionalities.
---

## Sprint Retrospective
### What went well in this sprint? (Successes)
* We took the initiative to start the multiplayer feature early and adapted quickly when the sprint priorities changed, showing strong ownership.
* Daily meetings helped us stay in sync when the teacher introduced new requirements mid-sprint.

### What went wrong in this sprint? (Challenges)  
* Overall team output was lower than in the previous sprint.
* Some members didn’t contribute as much outside of meetings, leading to uneven task distribution.
* Last time scrunching (2-3 days before sprint presentation).

### What improvements will we implement in the next sprint? (Continuous Improvement Recommendations)
* Encourage more communication outside of meetings, especially for pair programming or feature debugging.
* Encourage team building activities outside of development.

## About daily meetings..
We discussed the roles each team member would play going forward.
We set up our iterative development plan and set goals for the next sprint.
 

