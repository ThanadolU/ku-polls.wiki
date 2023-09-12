# Goal
Add user authentication and allow each user only 1 vote per poll.

# Features
1. A visitor must authenticate (login) in order to submit a vote or change his vote(s).
2. An authenticated user gets only 1 vote per poll.
3. A user can change his vote on a poll during the voting period and his new vote replaces his old vote.
4. If a user selects a poll he already voted on, the list of choices shows which choice he/she previously selected. For example, a radio button is selected for his previous choice.
5. When a user submits a vote there is visual confirmation of his vote, such as a message on the next page he is shown.
6. A visitor can login and logout.
7. A link for “Login” or “Logout” is shown on most or all web pages. In good UI design these links appear in the same place on every page (e.g. a common header or sidebar).

# Milestone
* User can log in and log out.
* 1 user can vote for only 1 choice per question.
* Users can change a choice that he/she already voted and it should show the previously selected.
* UI Improvement

# Acceptance Criteria
* All unit tests pass
* Users can vote when authenticated only.
* Users can login and logout.