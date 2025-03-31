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
Description: 
Estimated Effort: 1 hours  
Acceptance Criteria:


---


## **Sprint Review**

**Progress on User Stories**  
This sprint focused heavily on multiplayer functionality, both local and networked, which consumed a large portion of the development time. While we achieved less overall compared to the previous sprints, the complexity of the multiplayer system justified the slower pace.  
We began the initial design for the multiplayer feature early in the sprint. However, during development, the instructor introduced new mandatory requirements, which shifted our priorities temporarily. Despite this, we successfully implemented the multiplayer feature and is waiting for testing using Java sockets. The local multiplayer feature is now fully functional and marks a major technical milestone.  
Several smaller stories were also completed:
* We improved the GUI, making it larger and more user-friendly.
* We fixed a bug where special card text would overwrite game text, improving the overall user experience.
* The game now correctly resets bets after each round and ends when a player or the dealer runs out of money.

**Implemented Features**  
* Local Multiplayer Support – Multiple players can now play from the same computer.
* Improved GUI – Interface is now larger and easier to interact with.
* Betting Reset & Game Termination – The game logic now handles edge cases like players running out of money.
* Special Card Text Bug Fix – Cleaned up display logic to prevent UI overlap.

**Challenges & Resolutions**  
* **Time-Consuming Multiplayer Work** – The multiplayer system required significant planning, testing, and iteration. Although it slowed other developments, it lays the foundation for a better gaming experience moving forward.
* **Mid-Sprint Requirement Changes** – Teacher-imposed requirements disrupted initial plans, but the team adapted quickly.
* **Lower Overall Output** – Less was accomplished than in the previous sprints due to the heavy focus on backend multiplayer logic.

**Pending Tasks & Future Improvements**  
#TODO
---

## Sprint Retrospective
### What went well in this sprint? (Successes)
* We took the initiative to start the multiplayer feature early and adapted quickly when the sprint priorities changed, showing strong ownership.
* Daily meetings helped us stay in sync when the teacher introduced new requirements mid-sprint.

### What went wrong in this sprint? (Challenges)  
* Overall team output was lower than in the previous sprint.
* Some members didn’t contribute as much outside of meetings, leading to uneven task distribution.

### What improvements will we implement in the next sprint? (Continuous Improvement Recommendations)
* Encourage more communication outside of meetings, especially for pair programming or feature debugging.
* Encourage team building activities outside of development.

## About daily meetings..
#TODO
 

