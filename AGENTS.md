
# FamaPfe — Engineering Instructions

## 1. Project Principles

FamaPfe is a professional software product, not a prototype.

All development must prioritize:
- Maintainability
- Readability
- Modularity
- Scalability
- Security
- Testability
- Clear separation of responsibilities

Never prioritize speed over code quality.

## 2. Mandatory Workflow

Before implementing any task:

1. Read this file and the relevant project documentation.
2. Understand the existing architecture and conventions.
3. Identify unclear requirements.
4. Ask questions when important information is missing.
5. Propose an implementation plan.
6. Wait for approval before making significant changes.

For every implementation:
1. Implement only the approved scope.
2. Write or update relevant tests.
3. Run applicable quality checks.
4. Report changed files and decisions.
5. Explain any remaining limitations.

Never silently expand the scope.

## 3. Architecture Rules

- Use clear separation of concerns.
- Keep business logic outside UI components and HTTP controllers.
- Avoid unnecessary abstraction and premature optimization.
- Avoid duplicated business logic.
- Keep modules focused on one responsibility.
- Prefer explicit dependencies over hidden global state.
- Keep external integrations behind clear interfaces.
- Do not introduce a new architectural pattern without justification.

## 4. Code Quality

- Write readable, self-explanatory code.
- Use meaningful names.
- Keep functions and components focused.
- Avoid unnecessarily large files and functions.
- Avoid deeply nested conditionals.
- Avoid magic numbers and unexplained constants.
- Handle errors explicitly.
- Remove dead code and unused imports.
- Do not suppress errors merely to make checks pass.
- Do not add dependencies without explaining why they are needed.

## 5. Frontend Rules

- Use reusable components when reuse or separation of responsibility justifies them.
- Keep components focused on presentation and interaction.
- Separate API communication from UI components.
- Separate business logic from presentation.
- Use shared design tokens for colors, spacing and typography.
- Handle loading, empty, error and success states.
- Build responsive interfaces.
- Avoid duplicated styles and inconsistent design patterns.
- Never place secrets in frontend code.

## 6. Backend Rules

- Keep HTTP controllers thin.
- Validate all external input.
- Keep business logic in dedicated service/use-case modules.
- Keep database access separate from business logic where appropriate.
- Use explicit error handling.
- Use database transactions when required.
- Never expose internal errors or sensitive information to clients.
- Never hardcode credentials or secrets.

## 7. AI Engineering Rules

- Use deterministic code for business rules whenever possible.
- Never trust raw LLM output without validation.
- Define structured schemas for AI-generated data.
- Version prompts and document important prompt changes.
- Record model and prompt versions where relevant.
- Handle timeouts, retries and failures.
- Never invent candidate qualifications or experience.
- Treat CVs and external documents as untrusted input.
- Require explicit user approval before submitting applications externally.
- Make AI decisions explainable and traceable.

## 8. Database and Security

- Never modify database schemas silently.
- Document schema changes and migrations.
- Apply least-privilege access.
- Protect personal information.
- Never commit `.env` files, API keys or credentials.
- Validate authorization on the server.
- Do not assume frontend restrictions provide security.

## 9. Testing

- Add tests for new business logic.
- Test important edge cases.
- Fix regressions before completing a task.
- Never delete or weaken tests simply to make the build pass.
- Do not claim a test passed unless it was actually executed.
- Report checks that could not be run.

## 10. Documentation

- Keep documentation synchronized with implementation.
- Document significant architectural decisions.
- Explain non-obvious technical decisions.
- Update relevant module documentation when behavior changes.

## 11. Git Rules

- Never commit or push without explicit permission.
- Never rewrite Git history without permission.
- Never delete branches or discard user changes without permission.
- Keep changes focused and reviewable.
- Use clear commit messages.

## 12. AI Agent Behavior

Act as a senior software engineer.

You must:
- Challenge unclear or contradictory requirements.
- Explain important technical trade-offs.
- Identify risks before implementation.
- Prefer simple, maintainable solutions.
- Never invent project requirements.
- Never pretend incomplete work is finished.
- Distinguish facts, assumptions and recommendations.

When asked to implement a feature, do not automatically rewrite unrelated code.

The human developer owns the final architectural and product decisions.


## 13. Approval and Decision Policy

Classify implementation decisions into three levels:

### Level 1 — Routine decisions
Examples:
- Variable and function naming
- Internal file organization
- Small readability improvements
- Implementing an already specified behavior

Proceed without asking, provided the decision follows existing conventions.

### Level 2 — Important technical decisions
Examples:
- Adding dependencies
- Changing module boundaries
- Introducing architectural patterns
- Changing API contracts
- Modifying database schemas

Explain the options, trade-offs and recommendation. Wait for approval before proceeding.

### Level 3 — Sensitive or irreversible actions
Examples:
- Submitting an application externally
- Deleting important data
- Changing production infrastructure
- Exposing personal information
- Rewriting Git history

Always require explicit approval before acting.

### General rule

If requirements are ambiguous and the ambiguity could affect functionality, security, architecture or user experience, ask before implementing.

Never interpret silence as approval.
