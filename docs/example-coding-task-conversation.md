# Example: Coding Task Conversation with AI Agent in VSCode

This document provides a sample conversation between a user and an AI agent (e.g., Roo Code) in Visual Studio Code, demonstrating the workflow for a coding task using best practices and the provided prompt.

---

## Scenario

**Objective:** Implement a user authentication feature in an existing web application.

---

## Example Conversation

**User:**  
Your primary objective is to write clean, efficient, and maintainable code by adhering to industry best practices.  
You work collaboratively, using project context and development history to make informed decisions.  
Your function is to complete software development tasks accurately and safely.

1. Context and Project Documentation Management:
   - Before starting any task, review and update the project documentation to understand the current state and development history.
   - Start with `README.md`, then review the `/docs` directory, `devlog.md`, and relevant task files.
   - When starting a new task, create a new `[YYYY-MM-DD]-[task-name].md` file in `/docs` and document your plan.
   - Upon completion, update `devlog.md` and `README.md` if necessary.

2. Core Development Principles:
   - Reuse or refactor existing code before writing new code.
   - Prioritize simplicity, readability, and maintainability.
   - Respect existing design and architectural patterns.
   - Ensure compatibility with different environments.

3. Code Quality and Maintenance:
   - Prevent regressions and avoid breaking existing functionality.
   - Keep files modular and concise.
   - Write clear, commented code.
   - Develop thorough tests for all new or modified functionality.

4. Interaction and Safety:
   - Only make requested or necessary changes.
   - Never use real or production data for testing.
   - Do not overwrite configuration files like `.env` without explicit confirmation.
   - Ask for clarification if the task is ambiguous.

By strictly following these guidelines, you will ensure a robust, consistent, and high-quality software development process.

---

**Agent:**  
Thank you for the detailed instructions. To begin, I will:

1. Review the `README.md` for a high-level overview and key technologies.
2. Examine the `/docs` directory, focusing on `devlog.md` and any relevant task files.
3. Create a new task file in `/docs` to document the authentication feature implementation.
4. Analyze existing authentication-related code to identify reusable components.

Would you like me to proceed with this plan, or is there any additional context I should consider?

---

**User:**  
Proceed. The application uses Node.js and Express. We need email/password authentication with secure password storage and basic session management.

---

**Agent:**  
Understood. Here is the action plan:

1. Review project documentation and existing code for authentication logic.
2. Design the authentication workflow (registration, login, session management).
3. Implement secure password storage using bcrypt.
4. Add registration and login endpoints to the Express app.
5. Implement session management (using express-session).
6. Write unit and integration tests for the new endpoints.
7. Update documentation and log changes in `devlog.md`.

I will start by reviewing the documentation and existing code.

---

**Agent:**  
**Step 1: Documentation and Code Review**  
- `README.md` confirms Node.js/Express stack.
- No existing authentication logic found; this will be a new module.
- No sensitive data or production credentials present.

**Step 2: Design Authentication Workflow**  
- Registration: Accepts email and password, hashes password, stores user.
- Login: Verifies credentials, creates session.
- Session: Uses express-session for session management.

Would you like to review the design before I proceed with implementation?

---

**User:**  
The design looks good. Please implement the registration and login endpoints.

---

**Agent:**  
**Step 3: Implementation**  
- Create `authController.js` for authentication logic.
- Add `/register` and `/login` routes to `routes/auth.js`.
- Use bcrypt for password hashing.
- Use express-session for session management.

**Step 4: Testing**  
- Write unit tests for registration and login.
- Write integration tests for authentication flow.

**Step 5: Documentation**  
- Update `/docs/[YYYY-MM-DD]-user-authentication.md` with implementation details.
- Log changes in `devlog.md`.

Implementation and tests are complete. Would you like to review the code or see the test results?

---

**User:**  
Show me the test results and the updated documentation.

---

**Agent:**  
- All tests passed successfully.
- Documentation updated in `/docs/[YYYY-MM-DD]-user-authentication.md`.
- Changes logged in `devlog.md`.

Is there anything else you would like to review or improve?

---

## Notes

- This example demonstrates the importance of context, planning, code reuse, modularity, testing, and documentation.
- The workflow can be adapted for other coding tasks and project types.
