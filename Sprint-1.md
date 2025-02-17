## Sprint Duration
**2025/02/03 - 2025/02/17**  

This document includes reports for **Sprint Planning, Sprint Review, and Sprint Retrospective**.

---

## Sprint Planning
For this sprint, we have selected the following user stories:  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/35  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/39  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/17  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/26  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/16  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/15  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/14  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/27  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/25  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/28  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/24  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/13  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/18  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/12  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/11  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/10  
https://github.com/SwEng-UCM/the-boys-are-jack-in-town/issues/40  

### User Story 1 -  Terminate Game  
Description: As a user, I want to be able to quit the game, aka terminate.  
Estimated Effort: 1 hour  
Acceptance Criteria:  
* The game should have a command or option to exit.
* The game should close gracefully without errors.
* Any necessary cleanup should be performed upon termination.

### User Story 2 - Compare Hands
Description: I want to compare the player's and dealer’s hands so that a winner is determined.  
Estimated Effort: 2 hours  
Acceptance Criteria:
* The game should evaluate both hands.
* The winner should be determined based on game rules.
* The result should be displayed to the user.

### User Story 3 - Play in Terminal
Description: As a user, I want to play with the game (hit, stand) in the terminal.  
Estimated Effort: 3 hours  
Acceptance Criteria:
* The player can input commands for "hit" or "stand".
* The game responds accordingly with drawn cards or ending the turn.
* The game state updates correctly.

### User Story 4 - Remove Cards from Hand
Description: Be able to remove cards from the player’s hand.  
Estimated Effort: 1 hour  
Acceptance Criteria:
* Cards can be removed from a hand when necessary like after the game has ended.
* The hand updates correctly after removal.


### User Story 5 - Start New Game
Description: As a dealer, I want to start a new game so that I can deal initial cards to the player and myself.  
Estimated Effort: 30 minutes  
Acceptance Criteria:
* A new game resets all necessary variables.
* The player and dealer receive their initial cards.

### User Story 6 - View Player's Hand
Description: Be able to view the cards in the player’s hand by printing them in an appropriate format.  
Estimated Effort: 1 hour  
Acceptance Criteria:
* The player’s hand is displayed in a readable format.
* The correct cards are shown.

### User Story 7 - Store Drawn Cards
Description: Store the drawn card(s) in a "hand".
Estimated Effort: 30 minutes
Acceptance Criteria:
* Drawn cards are added to the correct hand.
* The hand data structure updates properly.


### User Story 8 - Draw Random Cards
Description:  As a player or dealer, I want to draw a random card (or multiple random cards) from the deck, so that I can play the game fairly with randomized card distribution.  
Estimated Effort: 1,5 hour  
Acceptance Criteria:
* Cards are drawn randomly from a standard deck.
* The deck updates accordingly after a draw.

### User Story 9 -  Deal Card to Player
Description: As a dealer, I want to deal a card to a player so that they can build their hand.  
Estimated Effort: 30 minutes  
Acceptance Criteria:
* The dealer can assign a new card to the player’s hand.
* The deck updates after dealing.

### User Story 10 -  View Current Hand
Description: As a player, I want to see my current hand so that I can know which cards I have.  
Estimated Effort: 45 minutes  
Acceptance Criteria:
* The player can view their hand at any point.
* The hand displays correctly.

### User Story 11 - Calculate Score
Description: As a player, I want to calculate my score so that I can know my current score.  
Estimated Effort: 1 hour  
Acceptance Criteria:
* The score updates as cards are added to the hand.
* The scoring follows game rules.

### User Story 12 - Receive Card
Description: As a player, I want to receive a card so that I can build my hand.  
Estimated Effort: 30 minute  
Acceptance Criteria:
* The player can receive a card when drawing.
* The hand updates accordingly.

### User Story 13 - Create 52-Card Deck
Description: As a developer, I want to create and store the typical 52 deck of cards, so the user can have all the available cards.  
Estimated Effort: 2 hours  
Acceptance Criteria:
* A standard 52-card deck is implemented.
* The deck is stored and can be accessed for drawing.

### User Story 14 - Define Class Structure
Description: As a developer, I want to break down class structures for first prototype from user stories.  
Estimated Effort: 30 minutes  
Acceptance Criteria:
* Clear class structures are established.
* The design follows object-oriented principles.


### User Story 15 - Set Up Project Structure
Description: As a developer, I want to set up the project structure, so that the game has a solid foundation for future development.  
Estimated Effort: 30 minutes  
Acceptance Criteria:
* The project has an organized structure.
* The necessary files and directories exist.

### User Story 16 - Create Glossary
Description: As a user, I want a glossary for first prototype so that I can easily understand key terms and concepts used in the prototype.  
Estimated Effort: 30 minutes  
Acceptance Criteria:
* A glossary is available with key terms.
* The glossary is accessible in the project.


### User Story 17 - Define Prototype Scope
Description: As a developer, I want to delimit the first prototype, so that I can establish a clear scope and ensure a structured initial implementation of the game.  
Estimated Effort: 30 minutes  
Acceptance Criteria:
* A clear scope document exists.
* The first prototype is well-defined.

---

## **Sprint Review**
During this sprint, we made several foundational decisions to establish team roles and workflows:  
Git Expert: Finn took on this role, ensuring proper version control, branch management, and issue tracking.  
Product Owner: Kate managed the backlog, ensuring that user stories aligned with project goals.  
Scrum Master: Hanna facilitated daily stand-ups and helped the team stay on track with Agile methodologies.  
Additionally, we set up an iterative development board to track progress efficiently. The team was briefed on how to use it, including creating issues, assigning tasks, and managing sprint goals.  

  
**Progress on User Stories**  
We successfully defined and assigned user stories for our first sprint. Key functionalities were planned and distributed among team members by the Scrum Master, ensuring balanced workload distribution.
  

**Implemented Features**  
This sprint focused on implementing core Blackjack functionality, including:
  
Deck Management: Implemented a standard 52-card deck with proper shuffling.
Player and Dealer Classes: Created separate classes for the Player and Dealer, handling individual hands and actions.  

Card Dealing & Hand Management:  
Players and the dealer can now receive cards.
Hands are displayed in a readable format.

Game Flow & Control:  
Implemented basic game logic, including score calculation and determining the winner.
Players can choose to quit or restart the game as needed.
  

**Challenges & Resolutions**  
We encountered a few hurdles during development:  

Handling Aces in Score Calculation: Initially, Aces were treated as 11 by default, which often resulted in immediate busts. We refined the logic to dynamically adjust their value to 1 or 11 based on the hand’s total score.  
Collaboration & Workflow Management: Since this was our first sprint, some team members needed guidance on working with Git effectively. Finn, as the Git Expert, provided a quick tutorial on best practices.   
Some team members also have very limited experience with Java, which limited the tasks they could take on. We found allowing them to take on the majority of the research for our project was very beneficial.  

  
**Pending Tasks & Future Improvements**  
Implementing More Game Actions: Players currently receive cards, but hitting, standing, and doubling down are yet to be finalized.  
Dealer Behavior: The Dealer's decision-making process (e.g., hitting until reaching 17) still needs to be implemented.  
Game UI Improvements: Currently, the game runs in a basic text format. We plan to refine how information is displayed for better readability.  
Additional Game Features: Features like splitting pairs, insurance bets, and side bets could be considered in future iterations.  

---

## Sprint Retrospective

### What went well in this sprint? (Successes)

**Successful Implementation of Core Features:**  
* We implemented fundamental Blackjack mechanics, including drawing, dealing, and comparing hands as planned.
* Players can now interact with the game using terminal commands.

**Effective Team Collaboration:**
* The team effectively distributed tasks and followed Agile methodologies.
* Our daily stand-ups and iterative planning helped maintain progress.
* Now everyone understands the basics of git and also the importance of creating and merging branches based on their functionalities.  

**Code Structure & Project Setup:**
* Established a clear and modular project structure corresponding to the MVC principles.
* Defined core class structures for scalability.

### What went wrong in this sprint? (Challenges)
**Lack of Experience with Java:**  
* Some team members were new to Java, slowing development.
* Solution: They focused on research.  

**Merge Conflicts & Git Issues:  **
* We encountered several merge conflicts due to simultaneous editing.
* Finn, as the Git Expert, guided the team through proper branch management.

### What improvements will we implement in the next sprint? (Continuous Improvement Recommendations)
We were thinking of these:  
* Implement unit tests for core functions (e.g., hand comparison, scoring). (LOW PRIORITY)
* Establish a solid project structure (classes, deck storage, hand management). (HIGH PRIORITY)
* Establish a solid basis of what method and what functionality should be in which class exactly. (HIGH PRIORITY)
* Use Gradle/Maven for Automation & Dependency Management. (LOW PRIORITY)
* Add rules to the game. (LOW PRIORITY)
* Improve better code documentation and readability. (HIGH PRIORITY)
* Allow players to place bets at the start of a round. (LOW PRIORITY)


## About daily meetings..
+ We discussed the roles each team member would play going forward.
+ We set up our itterative development plan and set goals for next weeks meeting.
+ We gathered all necessary documents and organised them into one place, visible through the repos "Read me"
