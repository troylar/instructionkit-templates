# InstructionKit Templates - Development Guidelines

## Git Commit Standards

### Commit Message Format

All commits MUST follow this format:

```
type(scope): description (#issue)

Detailed description of changes...

Closes #issue

🤖 Generated with [Claude Code](https://claude.com/claude-code)
```

**Important**: Do NOT include `Co-Authored-By: Claude <noreply@anthropic.com>` in commit messages.

### Commit Types
- `feat`: New feature or instruction
- `fix`: Bug fix or correction
- `docs`: Documentation updates (including instruction content)
- `refactor`: Code or instruction restructuring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

### Scope
- Instruction name (e.g., `terraform`, `python`, `typescript`)
- `repo` for repository-level changes
- Component name for other changes

### Examples

```
docs(terraform): update to modern Terraform 1.7+ best practices (#1)

- Add version requirements and provider configuration
- Enhanced module structure with tests directory
- Added advanced variable validation

Closes #1

🤖 Generated with [Claude Code](https://claude.com/claude-code)
```

```
feat(python): add async/await best practices (#5)

- Document asyncio patterns
- Add concurrent.futures examples
- Include error handling for async code

Closes #5

🤖 Generated with [Claude Code](https://claude.com/claude-code)
```

## GitHub Issue Requirement

**ALL work MUST be tied to a GitHub issue. No exceptions.**

Before starting ANY work:

1. **Check**: Does a GitHub issue exist for this work?
2. **Create if missing**: Use `gh issue create` with:
   - Clear title describing the work
   - Description with context and acceptance criteria
   - Appropriate labels: `enhancement`, `bug`, `documentation`, etc.
3. **Reference in commits**: Every commit MUST reference the issue number using `(#issue)` format
4. **Reference in PRs**: Every PR MUST reference issues using `Closes #123` or `Fixes #456`

## Branch Strategy

- **Main**: Always deployable, protected (no direct pushes)
- **Feature Branches**: `issue-###-short-description` format
- **Example**: `issue-1-terraform-best-practices-update`

## Pull Request Process

1. Create a feature branch from main
2. Make your changes and commit with issue references
3. Push the feature branch
4. Create a PR that references the issue
5. Wait for review and approval
6. Merge via GitHub UI (no force push)

## Instruction File Guidelines

### Structure

All instruction files should follow this structure:

```markdown
# [Technology] Best Practices

## Purpose
Brief description of what this instruction guides.

## Core Principles

### 1. First Principle
Explanation with examples...

### 2. Second Principle
Explanation with examples...

## Key Points

- Bullet list of main takeaways

## When to Apply

- List of use cases
```

### Quality Standards

Good instructions should:
- Be specific and actionable
- Include code examples (good and bad)
- Explain the "why" not just the "what"
- Focus on modern best practices
- Be concise but comprehensive
- Include "When to Apply" section

### Version Updates

When updating an instruction:
1. Create a GitHub issue describing the updates
2. Update the instruction file
3. Update the description in `instructionkit.yaml` if significantly changed
4. Bump the repository version in `instructionkit.yaml` using semantic versioning:
   - MAJOR: Breaking changes to instruction format
   - MINOR: New instructions or significant enhancements
   - PATCH: Bug fixes or minor improvements

## Repository Metadata

The `instructionkit.yaml` file contains:
- Repository metadata (name, version, description)
- Instruction definitions with tags
- Bundle definitions grouping related instructions

When adding a new instruction:
1. Create the instruction file in `instructions/`
2. Add an entry to the `instructions` section in `instructionkit.yaml`
3. Consider adding it to relevant bundles
4. Update the README.md table

## Testing Changes

Before submitting a PR:
1. Validate markdown formatting
2. Check code examples for syntax errors
3. Ensure examples follow the best practices being taught
4. Test installation with InstructionKit CLI (if available)

## Code of Conduct

- Be respectful and constructive in reviews
- Focus on improving instruction quality
- Share knowledge and best practices
- Help maintain consistency across instructions
