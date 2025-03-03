## Sprint Duration
**2025/02/18 - 2025/03/04**  

This document includes reports for **Sprint Planning, Sprint Review, and Sprint Retrospective**.
---
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/48  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/70  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/50  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/49  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/52  

### User Story 1 - Reveal Dealer's Hidden Card  
Description: I want to reveal the dealer's hidden card at the appropriate moment so that the game follows standard blackjack rules.  
Estimated Effort: 1 hour  
Acceptance Criteria:
* The dealer's hidden card is revealed when necessary.
* The game logic follows standard blackjack rules.

### User Story 2 - Research Game Rules  
Description: As a researcher, I want to explore different rules for the game.  
Estimated Effort: 2 hours  
Acceptance Criteria:
* A document is created outlining various blackjack rule variations.
* The team discusses and decides which rules to implement.

### User Story 3 - Implement Main Menu  
Description: As a player, I want to see a menu page with options when I start the game.   
Estimated Effort: 2 hours  
Acceptance Criteria:
* A main menu is displayed upon game start.
* Options such as "Start Game," "Rules," and "Exit" are available.

### User Story 4 - Develop Interactive Demo  
Description: As a player, I want to have a DEMO to interact with a graphical interface instead of just the terminal so that the game is more engaging.  
Estimated Effort: 5 hours
Acceptance Criteria:
* A basic GUI-based demo is implemented.
* Players can interact with the demo.

### User Story 5 - Allow Game Restart
Description: As a developer, I want to implement that the user can restart the game after each round.  
Estimated Effort: 1.5 hours  
Acceptance Criteria:
* Players can restart the game without relaunching the application.
* The game state resets appropriately.

### User Story 6 - Improve Code Documentation  
Description: As a developer, I want to improve code comments and documentation so that the project is easier to maintain.  
Estimated Effort: 30 minutes  
Acceptance Criteria:
* Code is well-documented and follows standard commenting practices.

---


## **Sprint Review**

**Progress on User Stories**  
We successfully completed and closed all the selected user stories for this sprint. The implemented features improved game logic, user experience, and documentation clarity.  
  
**Implemented Features**  
* Dealer's Hidden Card Reveal: The dealer's hidden card is now revealed at the appropriate moment.
* Main Menu Implementation: Players now see a menu screen with multiple options when launching the game.
* Graphical Interface Demo: A simple graphical interface demo was added, making the game more visually engaging.
* Game Restart Feature: Players can restart the game after each round without relaunching the application.
* Improved Code Documentation: Code documentation and comments have been enhanced for better maintainability.
* Research on Blackjack Rules: A document on blackjack rule variations has been created for future reference.

**Challenges & Resolutions**  
**Integrating GUI with Existing Code:** Since the game was initially developed for the terminal, integrating the GUI elements was challenging. We refactored some functions to separate game logic from the user interface.  
  
**Pending Tasks & Future Improvements**  
* We want to add languages to the game.
* Log in page so every player can follow their achievements. For that, integrating a database using SQL.
* Betting system.

---

**Class diagram for blackjack as Console game: (Sprint1)**  
![Sprint 1 Class Diagram](https://github.com/SwEng-UCM/the-boys-are-jack-in-town/blob/main/doc%20pics/sprint1_classdiagram.png)  

**Class diagram for blackjack as Console game: (Sprint1)**  
![Sprint 2 Class Diagram](https://github.com/SwEng-UCM/the-boys-are-jack-in-town/blob/main/doc%20pics/sprint2_classdiagram.png)  

---

## Sprint Retrospective
### What went well in this sprint? (Successes)
* Integrated User Interface so finally everyone can enjoy the game to the fullest.
* Menu so everyone can understand the rules of the game before starting to play.

### What went wrong in this sprint? (Challenges)
* Need to adjust to another new member and show him the ropes.

### What improvements will we implement in the next sprint? (Continuous Improvement Recommendations)
* We want to add languages to the game.
* Log in page so every player can follow their achievements. For that, integrating a database using SQL.
* Betting system.
* Dealer being able to be another person in order for two people to play.

## About daily meetings..
We discussed the roles each team member would play going forward.  
We set up our iterative development plan and set goals for the next sprint.  
