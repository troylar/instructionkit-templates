# Git Workflow Best Practices

## Purpose
Guide AI assistants to use Git effectively for version control, collaboration, and code review. Apply to team workflows, open source projects, and personal development.

## Core Principles

### 1. Commit Messages

**Write clear, informative commit messages**:

```bash
# Good: Conventional Commits format
feat: add user authentication with JWT
fix: resolve memory leak in user service
docs: update API documentation for v2 endpoints
refactor: extract user validation logic into separate module
test: add integration tests for payment flow
chore: update dependencies to latest versions
style: format code with prettier
perf: optimize database queries for user lookup

# Good: Detailed commit message
feat: add user authentication with JWT

- Implement JWT token generation and validation
- Add middleware for protected routes
- Create login and logout endpoints
- Add refresh token functionality

Closes #123

# Good: Atomic commits (one logical change)
git commit -m "feat: add email validation"
git commit -m "feat: add password strength checker"
git commit -m "test: add tests for user validation"
```

```bash
# Bad: Vague commit messages
git commit -m "fix stuff"
git commit -m "updates"
git commit -m "WIP"
git commit -m "asdf"

# Bad: Too many changes in one commit
git commit -m "add feature, fix bugs, update docs, refactor code"
```

### 2. Branch Naming

**Use descriptive branch names**:

```bash
# Good: Structured branch names
feature/user-authentication
feature/payment-integration
bugfix/memory-leak-user-service
hotfix/critical-security-patch
refactor/database-layer
docs/api-documentation
chore/dependency-updates

# Good: Include ticket/issue number
feature/JIRA-123-user-authentication
bugfix/GH-456-fix-login-error

# Good: Personal branches for experimentation
username/experiment-new-architecture
username/spike-graphql-implementation
```

```bash
# Bad: Unclear branch names
git checkout -b fix
git checkout -b temp
git checkout -b test123
```

### 3. Branching Strategy

**Follow a consistent branching model**:

```bash
# Good: Git Flow (for release-based projects)
main                    # Production-ready code
├── develop            # Integration branch
│   ├── feature/auth   # Feature branches
│   ├── feature/payments
│   └── bugfix/login
├── release/v1.2.0     # Release preparation
└── hotfix/critical    # Emergency fixes

# Good: GitHub Flow (for continuous deployment)
main                    # Always deployable
├── feature/user-auth  # Feature branches
├── bugfix/api-error
└── hotfix/security

# Good: Trunk-Based Development (for high-velocity teams)
main                    # Main development branch
├── feature-flags      # Features behind flags
└── short-lived-branches  # < 2 days lifespan
```

### 4. Pull Requests

**Create comprehensive pull requests**:

```markdown
# Good: PR Title
feat: Add user authentication with JWT

# Good: PR Description
## Summary
Implements JWT-based authentication system for user login and session management.

## Changes
- Added JWT token generation and validation
- Implemented login/logout endpoints
- Created authentication middleware
- Added password hashing with bcrypt
- Implemented refresh token mechanism

## Testing
- [x] Unit tests for token generation
- [x] Integration tests for auth endpoints
- [x] Manual testing of login flow
- [x] Security audit of token handling

## Screenshots
[Include before/after screenshots for UI changes]

## Checklist
- [x] Code follows style guidelines
- [x] Tests added and passing
- [x] Documentation updated
- [x] No breaking changes
- [x] Reviewed own code

## Related Issues
Closes #123
Related to #456

## Deployment Notes
- Requires `JWT_SECRET` environment variable
- Database migration needed (run before deployment)
```

### 5. Code Review

**Conduct thorough code reviews**:

```markdown
# Good: Constructive review comments

## Requesting a Change
The error handling here could be improved. Consider wrapping the error with
additional context:

```python
try:
    result = process_data(data)
except ValueError as e:
    raise ProcessingError(f"Failed to process data: {e}") from e
```

## Suggesting Improvement
Consider extracting this logic into a separate function for reusability:

```python
def validate_email(email: str) -> bool:
    return bool(re.match(r'^[\w\.-]+@[\w\.-]+\.\w+$', email))
```

## Asking Questions
How does this handle the case where the user is already logged in?

## Praising Good Work
Excellent error handling! The detailed error messages will make debugging much easier.

## Security Concern
This endpoint is missing authentication. Should we add the `@require_auth` decorator?
```

```markdown
# Bad: Unhelpful review comments
"This is wrong"
"Fix this"
"???"
"I don't like this"
```

### 6. Merge Strategies

**Choose appropriate merge strategies**:

```bash
# Good: Merge commit (preserves history)
git checkout main
git merge --no-ff feature/user-auth
# Creates: "Merge branch 'feature/user-auth' into main"

# Good: Squash and merge (clean history)
git checkout main
git merge --squash feature/user-auth
git commit -m "feat: add user authentication"
# All feature commits become one

# Good: Rebase (linear history)
git checkout feature/user-auth
git rebase main
git checkout main
git merge feature/user-auth
# Fast-forward merge, linear history

# Strategy selection:
# - Merge commit: For important features, preserve context
# - Squash: For messy feature branches, clean main history
# - Rebase: For personal branches, linear history
```

### 7. Keeping Branches Updated

**Sync with upstream regularly**:

```bash
# Good: Update feature branch with main
git checkout feature/user-auth
git fetch origin
git rebase origin/main
# Or: git merge origin/main (if preserving merge commits)

# Good: Interactive rebase to clean history before PR
git rebase -i HEAD~5
# Reorder, squash, or edit commits

# Good: Resolve conflicts carefully
git status  # See conflicting files
# Edit files to resolve conflicts
git add resolved-file.py
git rebase --continue
```

### 8. Git Hygiene

**Keep repository clean and organized**:

```bash
# Good: Use .gitignore properly
# .gitignore
node_modules/
.env
.env.local
*.log
dist/
build/
.DS_Store
*.pyc
__pycache__/
.vscode/
.idea/

# Good: Remove merged branches
git branch -d feature/completed
git push origin --delete feature/completed

# Good: Prune remote branches
git fetch --prune

# Good: Stash work in progress
git stash save "WIP: implementing payment flow"
git stash list
git stash pop

# Good: Clean up untracked files
git clean -fd  # Remove untracked files and directories
```

### 9. Tagging and Releases

**Tag important versions**:

```bash
# Good: Semantic versioning tags
git tag -a v1.2.0 -m "Release version 1.2.0"
git push origin v1.2.0

# Good: Tag message format
git tag -a v1.2.0 -m "Release v1.2.0

Features:
- User authentication
- Payment integration

Bug fixes:
- Fixed memory leak in user service
- Resolved API rate limiting issue

Breaking changes:
- API endpoint /users changed to /api/v2/users
"

# Good: List tags
git tag -l "v1.*"

# Good: Checkout specific version
git checkout v1.2.0
```

### 10. Git Hooks

**Automate checks with Git hooks**:

```bash
# Good: Pre-commit hook (.git/hooks/pre-commit)
#!/bin/bash
# Run linter
npm run lint || exit 1

# Run formatter
npm run format || exit 1

# Run unit tests
npm run test:unit || exit 1

echo "Pre-commit checks passed!"

# Good: Pre-push hook (.git/hooks/pre-push)
#!/bin/bash
# Run full test suite
npm run test || exit 1

# Check for debug statements
if git diff --cached --name-only | xargs grep -n "console.log\|debugger"; then
    echo "Found debug statements! Remove before pushing."
    exit 1
fi

# Good: Commit message hook (.git/hooks/commit-msg)
#!/bin/bash
commit_msg=$(cat "$1")

# Check conventional commit format
if ! echo "$commit_msg" | grep -qE "^(feat|fix|docs|style|refactor|test|chore|perf)(\(.+\))?: .+"; then
    echo "Commit message must follow Conventional Commits format"
    echo "Example: feat: add user authentication"
    exit 1
fi
```

## Advanced Git Techniques

```bash
# Good: Cherry-pick specific commits
git cherry-pick abc123

# Good: Bisect to find bug introduction
git bisect start
git bisect bad  # Current commit is bad
git bisect good v1.0.0  # v1.0.0 was good
# Test each commit Git checks out
git bisect bad  # or git bisect good
git bisect reset

# Good: Reflog to recover lost commits
git reflog
git checkout -b recovery-branch abc123

# Good: Blame to find commit that changed line
git blame file.py
git show abc123  # See full commit

# Good: Diff between branches
git diff main..feature/user-auth
git diff --stat main..feature/user-auth

# Good: Show files changed in commit
git show --name-only abc123
```

## Collaboration Best Practices

```bash
# Good: Set up tracking branch
git checkout -b feature/new-feature
git push -u origin feature/new-feature

# Good: Fetch before starting work
git fetch origin
git checkout -b feature/my-feature origin/main

# Good: Regular communication
# - Comment on PRs promptly
# - Respond to review feedback
# - Update PR description when making changes
# - Use draft PRs for work in progress

# Good: Resolve conflicts collaboratively
# When conflicts occur:
# 1. Communicate with conflicting author
# 2. Understand both changes
# 3. Resolve thoughtfully
# 4. Test after resolution
```

## Git Configuration

```bash
# Good: Configure Git identity
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Good: Set default branch name
git config --global init.defaultBranch main

# Good: Set merge strategy
git config --global pull.rebase true

# Good: Enable helpful features
git config --global color.ui auto
git config --global core.editor "code --wait"
git config --global merge.tool vscode

# Good: Aliases for common commands
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.cm commit
git config --global alias.lg "log --oneline --graph --decorate --all"
```

## Key Points

- **Atomic commits** - One logical change per commit
- **Conventional commits** - Structured commit messages
- **Feature branches** - Isolate work from main
- **Regular sync** - Keep branch updated with main
- **Code review** - All changes reviewed before merge
- **Clean history** - Use rebase/squash for clarity
- **Descriptive branches** - Clear, structured names
- **Comprehensive PRs** - Include context, testing, checklist
- **Git hooks** - Automate quality checks
- **Tag releases** - Mark important versions
- **`.gitignore`** - Keep repository clean
- **Communicate** - Discuss changes, respond promptly

## When to Apply

Apply these practices to:
- Team software development
- Open source contributions
- Personal projects
- Code reviews
- Release management
- Collaborative workflows
