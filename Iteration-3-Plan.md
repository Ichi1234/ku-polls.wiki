## Goal
- Implement an authentication and authorization system for the poll application.
- Ensure all users are required to log in before they can vote.
- Maintain consistent CSS across all pages, including login, signup, and voting pages.
- Write unit tests to validate the new features and authentication functionality.

## Milestone
- **Authentication System Completed**: Users can create accounts, log in, and must authenticate before voting.
- **All Pages Have CSS**: Ensure all pages, including the new authentication pages (login, signup), are styled consistently.
- **Tests Added**: Write unit tests to cover new functionality such as authentication and authorization.

## Features
1. **User Authentication**
   - Users can create an account using a signup form.
   - Users can log in with their credentials.
   - Users must log in to access voting functionality.
   
2. **Authorization for Voting**
   - Prevent users from voting if they are not logged in.
   - Show relevant messages if a user attempts to vote without logging in.
   - Ensure logged-in users can see and participate in polls.

3. **Improved CSS**
   - Ensure consistent CSS styling across all pages, including:
     - Login page
     - Signup page
     - Voting page

## Acceptance Criteria
- **Functional Authentication System**: Users can successfully create accounts, log in, and access restricted voting areas after authentication.
- **Voting Restrictions**: Only logged-in users can access the voting feature.
- **Good Code Quality**: The code is optimized, well-organized, and follows best practices.
- **Website Stability**: The application runs without any crashes or unexpected behavior.
- **Comprehensive Unit Tests**: The new authentication and authorization features are thoroughly tested.