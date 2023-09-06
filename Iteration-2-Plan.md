# Goal
Add an end date to polls, improve the navigation and page layout, and add some useful methods so that views can query a poll using methods instead of testing attributes directly.

# Features
1. In the `Question` class. add an `end_date` attribute that is the ending date for voting.
   * `end_date` can be `null`. If it is null, then voting is allowed anytime after `pub_date`.
2. Add a default for the pub_date. The default is the current date and time.
3. In the Question class, add two methods:
   * `is_published` returns True if the current date is on or after the question’s publication date. Use local date/time, not UTC!
   * `can_vote` returns True if voting is allowed for this question
4. Modify your views code to use these methods instead of directly testing `question.pub_date >= something`.
5. Navigation Improvements
   * If someone goes to the base URL of the website, such as `http://localhost:8000/`, redirect them to the polls index page.
   * Add links so a visitor to view results without voting.
     * On polls index page, add a “Results” links for each question, so someone can view results without voting.
     * On the poll “detail” page, also add a link to “Results”.
   * Improve navigation between pages.
     * On the polls detail page, add a “Back to List of Polls” link so visitor can go back to the index.
     * On the voting results page, also add a “Back to List of Polls” link (same text message as above).
     * You can use any intuitive text or icon you like instead of “Back to List of Polls”; but be consistent.
     * Remove the “Vote again” link. A visitor should get only one vote per poll!

# Milestone
* Each poll has an end date and polls are closed after that date.
* Admin can modify end date.

# Acceptance Criteria
* All hyperlinks must not get an error.
* User can answer the polls and answer will saved to the database.
* Polls must be sorted by creation date.
* When the poll is not available user can't vote.
* When the poll end user can't vote it.
* Have a vote and result button on each poll.