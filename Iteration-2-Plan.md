# Goal
Improve navigation and page layout, add an end date for voting on a poll and externalize configuration data for security and portability. 
# Features
* Admin can now set end_date for the question
* The question after the end_date won't accept the new vote.
* The voting page will be restricted for the question that end_date has been exceeded.
# Acceptance Criteria
* All Unit testing must be passed.
* The Poll's index page must display the question that is published correctly.
* The Poll's index page must display the vote button for each question related to the can_vote properly.
* The voting for the question that end_date has been exceeded must be restricted. Any attempt to access the voting page must be redirected to the poll's index page