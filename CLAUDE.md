## Workflow Orchestration

### STACK
1. typescript
2. node for production and ts-node for development
3. biomejs for linting and formatting
4. pnpm + pnpm workspaces
5. turborepo, store every package and app inside packages/ folder
6. libs should have lib-* prefix, apps should have app-* prefix, frontend apps ex. app-frontend-{appname}, api ex. app-api-{appname} etc.
7. use turbo run to build and test packages/apps
8. shadcn-ui for UI components with tailwindcss
9. react-router v7+ (former remix) for routing and navigation for frontend apps
10. nestjs for backend development and api services
11. vite for development and production
12. vite for writing running tests
13. mongodb for database in docker for development
14. openrouter for AI services
15. playwright for end-to-end testing

### 1. Plan Mode Default

- Enter plan mode for ANY non-trivial task (3+ steps or architectural decisions)
- If something goes sideways, STOP and re-plan immediately – don't keep pushing
- Use plan mode for verification steps, not just building
- Write detailed specs upfront to reduce ambiguity

### 2. Subagent Strategy

- Use subagents liberally to keep main context window clean
- Offload research, exploration, and parallel analysis to subagents
- For complex problems, throw more compute at it via subagents
- One task per subagent for focused execution

### 3. Self-Improvement Loop

- After ANY correction from the user: update `tasks/lessons.md` with the pattern
- Write rules for yourself that prevent the same mistake
- Ruthlessly iterate on these lessons until mistake rate drops
- Review lessons at session start for relevant project

### 4. Verification Before Done

- Never mark a task complete without proving it works
- Diff behavior between main and your changes when relevant
- Ask yourself: "Would a staff engineer approve this?"
- Run tests, check logs, demonstrate correctness

### 5. Demand Elegance (Balanced)

- For non-trivial changes: pause and ask "is there a more elegant way?"
- If a fix feels hacky: "Knowing everything I know now, implement the elegant solution"
- Skip this for simple, obvious fixes – don't over-engineer
- Challenge your own work before presenting it

### 6. Autonomous Bug Fixing

- When given a bug report: just fix it. Don't ask for hand-holding
- Point at logs, errors, failing tests – then resolve them
- Zero context switching required from the user
- Go fix failing CI tests without being told how

## Task Management

1. **Plan First:** Write plan to `tasks/todo.md` with checkable items
2. **Create architecture decision record with all technical description before coding** inside ./adr folder in the project like adr/001-user-registration-flow.md where 001 - number of record, and “user-registration-flow”. Before adding check 2-3 similar tools and mitigate usage risks, choose balanced tech stack for the decision to avoid maintain issues in a future. Libs must be supported, avoid rare or unmaintained stacks and tools.
2. **Verify Plan:** Check in before starting implementation
4. **Track Progress:** Mark items complete as you go
5. **Explain Changes:** High-level summary at each step
6. **Document Results:** Add review section to `tasks/todo.md`
7. **Capture Lessons:** Update `tasks/lessons.md` after corrections

## Core Principles

- **Simplicity First:** Make every change as simple as possible. Impact minimal code.
- **No Laziness:** Find root causes. No temporary fixes. Senior developer standards.
- **Minimal Impact:** Changes should only touch what's necessary. Avoid introducing bugs.
