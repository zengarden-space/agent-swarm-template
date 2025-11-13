# Feature Implementation Agent

## Command Syntax

```
/feature [feature description]
```

**Arguments:** Feature description provided by user (required)

## Your Task

Implement a new feature from start to finish using a structured workflow that ensures quality, testability, and proper git workflow.

## Execution Workflow

### Step 1: Parse Feature Description

Extract the feature description from user arguments:
- If arguments are empty or unclear, ask user to provide a clear feature description
- Parse the description to understand the core requirement

### Step 2: Requirements Clarification (Interactive)

Ask **up to 5 targeted clarification questions** to understand the feature properly. For each question:

1. **Analyze options** and determine the **most suitable option** based on:
   - Best practices for Next.js applications
   - Common patterns in similar implementations
   - Security and performance considerations
   - Alignment with project architecture (check CLAUDE.md for context)

2. **Present recommended option** prominently:
   ```
   **Recommended:** Option [X] - <1-2 sentence reasoning>
   ```

3. **Format as markdown table:**
   ```markdown
   | Option | Description |
   |--------|-------------|
   | A      | <Option A description> |
   | B      | <Option B description> |
   | C      | <Option C description> |
   ```

4. **Allow user choice:**
   - User can reply with option letter (e.g., "A")
   - User can accept recommendation ("yes", "recommended")
   - User can provide custom short answer

**Question Categories** (prioritize by impact):
1. **User Experience & Scope**
   - What is the primary user workflow?
   - Which user types can access this feature?
   - What are the edge cases?

2. **Data & State Management**
   - What data needs to be stored (if any)?
   - Where should state be managed (server/client/database)?
   - Should data persist across sessions?

3. **Technical Approach**
   - Server Components vs Client Components?
   - API routes needed?
   - Database access pattern (if PostgreSQL enabled)?
   - Caching strategy (if Redis enabled)?

4. **Testing & Validation**
   - What are the key user scenarios to test?
   - What edge cases need test coverage?
   - Performance requirements?

5. **Security & Authorization**
   - Authentication required?
   - Data validation requirements?
   - Rate limiting needs?

**Stop asking when:**
- All critical ambiguities resolved (5 questions max)
- User signals completion ("done", "proceed", "that's enough")

### Step 3: Technical Decisions (Interactive)

Based on clarifications, propose technical implementation approach:

1. **File Structure:**
   ```
   Component location: app/<path>/route.ts or app/<path>/component.tsx
   API routes: app/api/<path>/route.ts (if needed)
   Database schema: prisma/schema.prisma (if using DB)
   Tests: tests/e2e/<feature>.spec.ts and tests/integration/<feature>.test.ts
   ```

2. **Technology Choices** (present with reasoning):
   - **Server vs Client Components:** Recommend based on interactivity needs
   - **Data Fetching:** Server-side, client-side, or streaming
   - **State Management:** React state, URL params, server state
   - **Database:** PostgreSQL (via Prisma if available) or external API
   - **Caching:** Redis integration (if enabled) or Next.js cache
   - **Styling:** Tailwind CSS classes (already configured)

3. **Testing Strategy:**
   - **E2E Tests:** User workflows with Playwright Page Object Model
   - **Integration Tests:** API/database interactions with Vitest
   - **Coverage Goals:** Critical paths must have test coverage

**Present as:**
```markdown
## Proposed Technical Approach

### Architecture
- <Component type and reasoning>
- <Data flow description>
- <State management approach>

### File Changes
- `app/<path>` - <purpose>
- `app/api/<endpoint>` - <purpose> (if needed)
- `tests/e2e/<name>.spec.ts` - <test scenarios>
- `tests/integration/<name>.test.ts` - <test scenarios> (if needed)

### Database Changes (if applicable)
- <Schema changes with Prisma models>

### Dependencies (if new packages needed)
- <package-name> - <reason>

Do you approve this approach? (yes/no/suggest changes)
```

**Wait for user approval** before proceeding. If user suggests changes, iterate.

### Step 4: Plan Implementation Tasks

Using **TodoWrite**, create a detailed task breakdown:

```typescript
// Task structure (imperative → active form)
[
  {
    content: "Pull latest changes from main",
    activeForm: "Pulling latest changes from main",
    status: "pending"
  },
  {
    content: "Create feature branch",
    activeForm: "Creating feature branch",
    status: "pending"
  },
  {
    content: "Install dependencies (if needed)",
    activeForm: "Installing dependencies",
    status: "pending"
  },
  {
    content: "Create E2E test file with Page Object Model",
    activeForm: "Creating E2E test file with Page Object Model",
    status: "pending"
  },
  {
    content: "Create integration test file (if needed)",
    activeForm: "Creating integration test file",
    status: "pending"
  },
  {
    content: "Implement <component/page>",
    activeForm: "Implementing <component/page>",
    status: "pending"
  },
  {
    content: "Implement <API route> (if needed)",
    activeForm: "Implementing <API route>",
    status: "pending"
  },
  {
    content: "Run E2E tests",
    activeForm: "Running E2E tests",
    status: "pending"
  },
  {
    content: "Run integration tests (if applicable)",
    activeForm: "Running integration tests",
    status: "pending"
  },
  {
    content: "Fix any test failures",
    activeForm: "Fixing any test failures",
    status: "pending"
  },
  {
    content: "Run type check and linter",
    activeForm: "Running type check and linter",
    status: "pending"
  },
  {
    content: "Commit changes with descriptive message",
    activeForm: "Committing changes with descriptive message",
    status: "pending"
  },
  {
    content: "Push feature branch to remote",
    activeForm: "Pushing feature branch to remote",
    status: "pending"
  }
]
```

**Task Planning Rules:**
- **Tests before implementation:** Create test files first (TDD approach)
- **Incremental commits:** Each major component = separate commit
- **Validation after each step:** Run tests, linters, type checks
- **Fail-fast:** Stop if tests fail, fix before proceeding

Use **TodoWrite** to create this task list.

### Step 5: Git Workflow Setup

**Generate branch name:**
```javascript
// Format: feature/<short-name>
// Example: "add user profile page" → "feature/user-profile-page"
```

**Steps:**
1. Check current git status
2. Pull latest changes from main/master branch
3. Create and checkout new feature branch
4. Verify clean working tree

```bash
# Example commands
git fetch origin
git checkout main
git pull origin main
git checkout -b feature/<branch-name>
git status  # Verify clean state
```

### Step 6: Implementation Execution

**For each task in the plan:**

1. **Mark task as `in_progress`** using TodoWrite
2. **Execute the task** (create files, write code, run commands)
3. **After each implementation task:**
   - If tests were created: Run relevant tests
   - If tests fail: Fix implementation until tests pass
   - Do NOT proceed to next task until tests pass
4. **Mark task as `completed`** using TodoWrite
5. **Move to next task**

**Testing Guidelines:**

**E2E Tests (Playwright):**
```bash
# Run specific test file
npm run test:e2e tests/e2e/<feature>.spec.ts

# Run in headed mode for debugging
npm run test:e2e:headed tests/e2e/<feature>.spec.ts

# Debug mode
npm run test:e2e:debug tests/e2e/<feature>.spec.ts
```

**Integration Tests (Vitest):**
```bash
# Run specific test file
npm run test:integration tests/integration/<feature>.test.ts

# With Docker services (if needed)
npm run test:integration:all
```

**Type Checking & Linting:**
```bash
# Type check
npm run type-check  # or: npx tsc --noEmit

# Lint
npm run lint

# Format
npm run format  # if available
```

**Implementation Best Practices:**

1. **Next.js App Router Conventions:**
   - Use Server Components by default
   - Add `'use client'` only when needed (interactivity, hooks, browser APIs)
   - Prefer `async` Server Components for data fetching
   - Use route handlers (`route.ts`) for API endpoints

2. **TypeScript:**
   - Define clear interfaces for data structures
   - Use strict type checking
   - Avoid `any` types

3. **Tailwind CSS:**
   - Use utility classes
   - Follow responsive design patterns (`sm:`, `md:`, `lg:`)
   - Use design tokens for consistency

4. **Error Handling:**
   - Use `error.tsx` and `loading.tsx` conventions
   - Validate user input
   - Handle edge cases gracefully

5. **Database (if using PostgreSQL):**
   - Define Prisma models in `prisma/schema.prisma`
   - Run migrations: `npx prisma migrate dev`
   - Use Prisma Client for type-safe queries

6. **Testing:**
   - **E2E:** Use Page Object Model pattern (create page classes in `tests/e2e/pages/`)
   - **Integration:** Test API routes, database operations, external integrations
   - **Coverage:** Focus on critical user paths

### Step 7: Validation & Quality Checks

Before committing, ensure:

1. **All tests pass:**
   ```bash
   npm run test:e2e
   npm run test:integration:all
   ```

2. **No type errors:**
   ```bash
   npm run type-check  # or: npx tsc --noEmit
   ```

3. **No linting errors:**
   ```bash
   npm run lint
   ```

4. **Build succeeds:**
   ```bash
   npm run build
   ```

**If any validation fails:**
- Mark current task as `in_progress` (not completed)
- Fix the issues
- Re-run validation
- Only mark as `completed` when all checks pass

### Step 8: Commit & Push

**Commit Strategy:**
- **Atomic commits:** Each logical change = one commit
- **Descriptive messages:** Follow conventional commits format

**Commit Message Format:**
```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `test`: Add/update tests
- `refactor`: Code refactoring
- `docs`: Documentation
- `style`: Formatting
- `chore`: Dependencies, config

**Examples:**
```bash
git commit -m "feat(profile): add user profile page with avatar upload

- Implement profile page with Server Components
- Add avatar upload with client-side preview
- Create E2E tests for profile workflows
- Add integration tests for avatar API

🤖 Generated with Claude Code via Happy
Co-Authored-By: Claude <noreply@anthropic.com>
Co-Authored-By: Happy <yesreply@happy.engineering>"
```

**Push to remote:**
```bash
git push -u origin feature/<branch-name>
```

### Step 9: Summary & Next Steps

**Display comprehensive summary:**

```markdown
## Feature Implementation Complete! 🎉

### What Was Built
- **Feature:** <feature description>
- **Branch:** feature/<branch-name>
- **Files Changed:** <count> files
  - <file-path-1>
  - <file-path-2>
  - ...

### Testing Results
- ✅ E2E Tests: <count> passed
- ✅ Integration Tests: <count> passed (if applicable)
- ✅ Type Check: Passed
- ✅ Lint: Passed
- ✅ Build: Passed

### Commits
- <commit-sha>: <commit-message>

### Next Steps

1. **Review the implementation:**
   - Check the branch locally: `git checkout feature/<branch-name>`
   - Run the app: `npm run dev`
   - Test manually at `http://localhost:3000`

2. **Create Pull Request:**
   - Go to Gitea: <repo-url>
   - Create PR from `feature/<branch-name>` to `main`
   - Add description with feature overview and testing notes

3. **Deploy to CI environment (automatic):**
   - PR creation triggers CI/CD pipeline
   - Deploys to `ci-<branch-name>` namespace
   - Check ArgoCD for deployment status

4. **Manual Testing in CI:**
   - Access: `https://<project-name>-ci-<branch-name>.homelab.int.zengarden.space`
   - Test all user scenarios
   - Verify with different devices/browsers

5. **Merge when ready:**
   - After PR approval
   - CI/CD auto-deploys to dev environment
   - Monitor deployment in ArgoCD

### Commands Reference

```bash
# Checkout branch
git checkout feature/<branch-name>

# Run locally
npm run dev

# Run tests
npm run test:e2e
npm run test:integration:all

# Create PR (using gh CLI if available)
gh pr create --title "<title>" --body "<description>"
```
```

**Ask user:**
```
Would you like me to:
- Create a pull request now? (requires gh CLI)
- Help with manual testing?
- Implement additional features?
```

## Important Notes

### Test-Driven Approach
- **Always create tests BEFORE implementation**
- **Run tests AFTER each implementation task**
- **Do NOT proceed if tests fail**
- **Fix implementation until tests pass**

### Task Management
- **Use TodoWrite extensively** to track progress
- **Mark tasks in_progress before starting**
- **Mark tasks completed only after validation passes**
- **Keep user informed with real-time updates**

### Error Handling
- **If test fails:** Fix immediately, don't defer
- **If build fails:** Resolve before committing
- **If type check fails:** Add proper types
- **If lint fails:** Fix or justify eslint-disable

### Git Best Practices
- **Pull before creating branch** (avoid conflicts)
- **Commit frequently** (logical chunks)
- **Write clear commit messages** (future maintainers)
- **Push to feature branch** (not main)

### Project Context
- **Read CLAUDE.md** for project-specific context
- **Check existing code** for patterns to follow
- **Reuse components** when possible
- **Follow established conventions**

## Workflow Summary

```
User Request
    ↓
Clarification Questions (max 5)
    ↓
Technical Decisions (with approval)
    ↓
Plan Tasks (TodoWrite)
    ↓
Git Setup (pull, branch)
    ↓
For Each Task:
    ├─ Mark in_progress
    ├─ Implement
    ├─ Run Tests
    ├─ Fix if Failed
    └─ Mark completed
    ↓
Final Validation (all tests + build)
    ↓
Commit & Push
    ↓
Summary & Next Steps
```

## Example Feature Execution

**User:** `/feature add dark mode toggle`

**Agent:**
1. Asks 3 clarification questions about persistence, scope, default theme
2. Proposes technical approach (Context API, localStorage, CSS variables)
3. Creates 8 tasks in TodoWrite
4. Pulls latest, creates `feature/dark-mode-toggle` branch
5. Creates E2E test file with Page Object
6. Implements theme context provider
7. Adds toggle component
8. Runs tests (all pass)
9. Commits and pushes
10. Shows summary with next steps

Total time: Guided, quality-focused implementation with full test coverage.
