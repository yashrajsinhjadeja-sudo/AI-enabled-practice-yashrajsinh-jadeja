# implementation outline

I would divide this work into three parts

Part 1 - Frontend Work
- Add a new component to for the poll creation in every group channel. This component should be a modal that pops up when the user clicks on the create poll button.
- In this component, the user should be able to enter the poll title, description, and options, poll type (single choice or multiple choice), and then click on the create button.
- The component should also have a cancel button to close the modal.
- Add a new component to display the poll for every user in the channel. This component should have a poll title, description, and options and there should be a vote button to vote on the poll. And the confirm button to confirm the vote. After the confirm button is clicked, the vote should be recorded in the database and the buttons for vote and confirm should be disabled.
- After the poll is created, there should be edit button and close poll button to the creator / authorized users of the poll.
- After the poll is closed, there should be not any else button except view results button for everyone.
- Be sure to make this look good on the mobile view.

Part 2 - Backend Work
- Create APIs to handle poll operations such as creating a poll, adding options, voting, fetching poll details, and closing or deleting a poll.
- Define a poll data model that includes poll title, description, options, poll type, creator, timestamps, and vote records.
- Implement logic to ensure a user can vote only once (or multiple times in case of multiple choice).
- Add validation for poll creation (e.g., minimum number of options, valid poll type).
- Handle time-bound polls by automatically marking them as closed after the specified duration.
- Implement permission checks so that only authorized users can create, edit, or delete polls.
- Store and update vote counts securely to maintain consistency of results.
- Expose APIs to fetch poll results and current vote status for users.

Part 3 - Integration work and verifying
- Connect frontend components with backend APIs for creating polls, voting, and viewing results.
- Ensure real-time updates (or periodic refresh) so users can see updated poll results.
- Write end-to-end test cases (e.g., using Playwright) to verify poll creation, voting, and result visibility.
- Add unit tests for backend logic (vote handling, permissions, poll state changes).
- Add frontend tests to verify UI behavior like voting, disabling buttons after vote, and poll state transitions.
- Validate edge scenarios like poll expiry, duplicate voting attempts, and unauthorized actions.