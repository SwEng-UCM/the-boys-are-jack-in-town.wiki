## Sprint Duration
**2025/02/03 - 2025/02/17**  

This document includes reports for **Sprint Planning, Sprint Review, and Sprint Retrospective**.

---

## Sprint Planning
For this sprint, we have selected the following user stories:
...

### User Story 1 - Task 1
Description: [Brief explanation of the user story and what it aims to achieve.]

Estimated Effort: [Story points or time estimate.]
Acceptance Criteria:
[List the criteria that define the successful implementation of the task.]

### User Story 2 - Task 2
Description: [Explanation of another selected user story.]
Estimated Effort: [Story points or time estimate.]
Acceptance Criteria:
[List the criteria that define the successful implementation of the task.]

---

**## Sprint Review**
During this sprint, we worked on the following aspects:
* [Highlight key decisions made, such as assigning Scrum Master and Product Owner roles.]
* [Summarize the progress made on user stories and any completed implementations.]
* [Discuss any challenges faced during implementation and how they were addressed.]
* [List features successfully implemented and their impact on the product.]
* [Mention any pending tasks or areas that need further improvement in future sprints.]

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
* [List aspects that were well-executed and contributed to a smooth workflow.]
* [Mention improvements in team coordination and development processes.]
### What went wrong in this sprint? (Challenges)
* [Identify areas where the sprint faced difficulties, such as delays, blockers, or miscommunication.]
### What improvements will we implement in the next sprint? (Continuous Improvement Recommendations)
* [Propose actionable improvements for better sprint execution.]
* [Suggest adjustments in planning, collaboration, or development practices.]


## In todays meeting..
+ We discussed the roles each team member would play going forward.
+ We set up our itterative development plan and set goals for next weeks meeting.
+ We gathered all necessary documents and organised them into one place, visible through the repos "Read me"
