		The Boys Are Jack In Town
Welcome to the official documentation for BlackJack 2.0, a software engineering group project developed by Finn Farell, Hanna Szalai, Kate O’Reilly, Haroun Riahi, David Jimenez and Emre Eryılmaz at Universidad Complutense de Madrid as part of the Software Engineering course. This document serves as a central hub for all project-related information, including sprint planning, development progress, technical documentation, and design decisions. The goal of this document is to design and develop a modern, feature-rich Blackjack game with a clean user interface, expandable architecture, and enhanced gameplay mechanics that go beyond traditional rules. The roles and responsibilities are Emre Eryilmaz as Document Lead, Finn Farell for Scrum Master, Haroun Riahi as Team Advocate, ………….
As the project continued, in every week at least one feature has been added to the code from our team member. For each Sprint, everybody would take some work and do it together or individually. The topics that Modular Game Design, Custom UI, Smart AI, Achievement System, Betting Mechanics, Wild Card Variants, Unıt Testing. For each feature, we worked on Sprints. 
1st Sprint: The main Idea was use user stories, understand and make a road plan about what should we do next.

1st User Story 1 – Terminate Game 
As a user, I want to be able to quit the game at any time so that I can end the session gracefully. 
**Acceptance Criteria:**
- Game has an "exit" command or option
- Closes without crashing
- Performs necessary cleanup

User Story 2 – Compare Hands 
As a user, I want the game to compare my hand with the dealer’s to determine a winner.
- Both hands are evaluated
- Winner is shown based on Blackjack rules
- Result displayed clearly to user

 User Story 3 – Play in Terminal
As a user, I want to interact with the game using terminal commands like “hit” and “stand”.
- Player can input "hit" or "stand"
- Game updates correctly based on input
- Turn ends appropriately

User Story 4 – Remove Cards from Hand
Be able to remove cards from a player’s hand when the game ends or resets.
- Hand clears after game ends
- UI/terminal reflects changes
User Story 5 – Start New Game 
As a dealer, I want to reset and deal a new hand to the player and myself.
- Variables reset
- Both players get initial cards
User Story 6 – View Player’s Hand 
As a player, I want to see my cards clearly in the terminal.
- Hand is displayed in readable format
- Cards reflect actual state

User Story 7 – Store Drawn Cards
Store the drawn cards in a player's hand for tracking.
- Cards added to correct hand
- Hand updates correctly

User Story 8 – Draw Random Cards
As a player or dealer, I want to draw random cards to ensure fairness.
- Random card drawn from deck
- Deck updates accordingly

User Story 9 – Deal Card to Player 
As a dealer, I want to deal cards to players during a round.
- New card is added to hand
- Deck size decreases

User Story 10 – View Current Hand
As a player, I want to see my current hand mid-game.
- Cards in hand displayed on demand
- No visual glitches

User Story 11 – Calculate Score 
As a player, I want to see my current score based on my hand.
- Score updates as cards are drawn
- Rules for Ace (1 or 11) applied correctly

User Story 12 – Receive Card 
As a player, I want to receive a new card when I hit.
- Card added to hand
- Hand updated visually

User Story 13 – Create 52-Card Deck
As a developer, I want to implement the standard 52-card deck.
- All 52 cards present
- Deck available globally

User Story 14 – Define Class Structure
As a developer, I want to design class structure for the game logic.
- Object-oriented principles used
- Core components separated (Player, Deck, Game, etc.)

User Story 15 – Set Up Project Structure 
As a developer, I want a clear file/folder structure for development.
- Packages and files well-organized
- Easy to navigate for all team members

User Story 16 – Create Glossary
As a user, I want a glossary to understand Blackjack and technical terms.
- Glossary includes key terms (e.g., "Hit", "Bust", "Stand")
- Easy to access from menu or help command

User Story 17 – Define Prototype Scope 
As a developer, I want to define what the first version of the game includes.
- Scope document exists
- Sets clear boundaries for MVP
