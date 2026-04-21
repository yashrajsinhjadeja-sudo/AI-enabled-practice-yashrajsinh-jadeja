# problem statement:

- Currently, many companies are using Mattermost as a chat server for internal communication among employees. We can see that there is no poll option in mattermost. If any decision wants to be taken by the majority of the users, then it is better to have a poll option, so we can eliminate the confusion at the meeting where the number of users are not small.

# Engineering Brief:

- The task here is to create a functionality of create a poll system for mattermost. This poll system should be able to create the polls, add the options, and allow the users to vote, and let users to see the results of the poll. The creator of the poll should be able to edit or delete the poll. There should be poll types like multiple choice, single choice.

- Functionalities:-
  1. Create a poll - An authorizes user on the mattermost/channel should be able to create a poll.
  2. Add options to the poll - An authorizes user on the mattermost/channel should be able to add options to the poll.
  3. Vote on the poll - An authorizes user on the mattermost/channel should be able to vote on the poll.
  4. View the results of the poll - An authorizes user on the mattermost/channel should be able to view the results of the poll.
  5. Edit or delete the poll - An authorizes user on the mattermost/channel with proper permissions should be able to edit or delete the poll.
  6. Poll types - There should be 2 poll types 1. multiple choice, 2. single choice.
  7. Creator of the poll should be able to add description to the poll.
  8. All votes should be securely recorded and protected to ensure the integrity of the poll results.
  9. A user can vote only once per poll (unless it’s a multiple-choice poll where multiple options can be selected).
  10. Every user can change the vote of the poll until he/she press the confirm button.
  11. A poll should be closed when all the members are voted.
  12. A authorized user or creator only can close the poll if every member of the channel not voted.
  13. Notifications for polls (creation, updates, closing) follow existing Mattermost notification behavior.

# Assumptions

- Only logged-in Mattermost users can create and vote in polls.
- By default, all members of the channel can vote unless restricted.
- Editing a poll may reset existing votes (or may not—this needs to be defined, so you’re assuming one behavior).
- Poll data (questions, options, votes) is stored securely and persists even after the poll closes.
- If a user leaves the channel, their previous vote still remains in the poll results.
