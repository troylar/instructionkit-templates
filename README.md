# InstructionKit Community Templates

> Comprehensive coding instructions for modern software development

A curated collection of high-quality, actionable coding instructions for AI assistants. These instructions guide AI tools like Claude Code, Cursor, GitHub Copilot, and Windsurf to write better code following industry best practices.

## About InstructionKit

This template repository is designed for use with [InstructionKit](https://github.com/troylar/instructionkit), a CLI tool that helps you manage and install coding instructions for AI assistants. InstructionKit provides an interactive terminal interface to browse, select, and install instructions from repositories like this one.

## What's Inside

This repository contains battle-tested instructions for:

### Programming Languages
- **Python** - Type hints, async/await, modern Python 3.8+ features
- **TypeScript** - Strict typing, discriminated unions, utility types
- **JavaScript** - ES6+, functional patterns, async/await
- **Go** - Idiomatic Go, goroutines, error handling
- **Rust** - Ownership, borrowing, safety, performance
- **Terraform** - Infrastructure as Code, modules, state management

### Cross-Cutting Concerns
- **API Design** - RESTful principles, GraphQL, versioning, documentation
- **Testing** - Unit, integration, E2E testing strategies
- **Git Workflow** - Branching, commits, pull requests, code review
- **Documentation** - README files, API docs, architecture diagrams
- **Security** - Authentication, authorization, encryption, OWASP Top 10

## Quick Start

### Prerequisites

**1. Install InstructionKit**

InstructionKit is a CLI tool for managing coding instructions across AI assistants. It requires Python 3.8+ and Git.

```bash
pip install instructionkit
```

Learn more at [https://github.com/troylar/instructionkit](https://github.com/troylar/instructionkit)

**2. Install Instructions Using Interactive TUI (Recommended)**

The easiest way to install instructions is using InstructionKit's interactive terminal interface:

```bash
# Download this template repository to your library
instructionkit download --repo https://github.com/troylar/instructionkit-templates

# Launch the interactive browser to select and install instructions
instructionkit install
```

The interactive TUI allows you to:
- Browse all available instructions from your library
- Search and filter by name or description
- Select multiple instructions using checkboxes
- Choose installation scope (Global or Project)
- Select target AI tools (Cursor, Windsurf, Claude Code)
- Preview installation paths before confirming

**3. Direct Installation (Alternative)**

For quick, one-off installations without adding to your library:

```bash
# Install a specific instruction directly
instructionkit install python-best-practices \
  --repo https://github.com/troylar/instructionkit-templates

# Install with project scope (current project only)
instructionkit install python-best-practices \
  --repo https://github.com/troylar/instructionkit-templates \
  --scope project

# Install from a local clone
git clone https://github.com/troylar/instructionkit-templates.git
instructionkit install python-best-practices --repo ./instructionkit-templates
```

## Available Instructions

### Individual Instructions

| Instruction | Description | Tags |
|------------|-------------|------|
| `python-best-practices` | Comprehensive Python development guidelines | python, backend, language |
| `typescript-best-practices` | Modern TypeScript practices with strict typing | typescript, frontend, backend |
| `javascript-best-practices` | Modern JavaScript ES6+ development | javascript, frontend |
| `go-best-practices` | Idiomatic Go development patterns | go, backend, language |
| `rust-best-practices` | Rust ownership, safety, and performance | rust, systems, language |
| `terraform-best-practices` | Infrastructure as Code with Terraform | terraform, infrastructure, devops |
| `api-design-principles` | RESTful and GraphQL API design | api, backend, architecture |
| `testing-practices` | Comprehensive testing strategies | testing, quality |
| `git-workflow` | Git workflows and best practices | git, workflow |
| `documentation-practices` | Technical documentation guidelines | documentation, practices |
| `security-best-practices` | Security and vulnerability prevention | security, practices |

### Bundles

Bundles group related instructions for easy installation:

| Bundle | Instructions | Use Case |
|--------|--------------|----------|
| `python-fullstack` | python, api-design, testing, security | Python backend development |
| `typescript-fullstack` | typescript, javascript, api-design, testing | TypeScript full-stack development |
| `devops-infrastructure` | terraform, git-workflow, security, documentation | DevOps and infrastructure |
| `backend-fundamentals` | api-design, testing, security, documentation, git-workflow | Backend development essentials |
| `complete-developer` | All instructions | Comprehensive professional setup |

## Usage Examples

### Install Python Development Stack

```bash
# Recommended: Using Interactive TUI
instructionkit download --repo https://github.com/troylar/instructionkit-templates
instructionkit install  # Select python-fullstack bundle from the TUI

# Alternative: Direct installation
instructionkit install python-best-practices \
  --repo https://github.com/troylar/instructionkit-templates
```

### Install Frontend Development Stack

```bash
# Recommended: Download repository, then use TUI to select typescript-fullstack
instructionkit download --repo https://github.com/troylar/instructionkit-templates
instructionkit install  # Select typescript-fullstack bundle

# Alternative: Direct installation
instructionkit install typescript-best-practices \
  --repo https://github.com/troylar/instructionkit-templates
```

### Install DevOps Stack

```bash
# Recommended: Use TUI to select devops-infrastructure bundle
instructionkit download --repo https://github.com/troylar/instructionkit-templates
instructionkit install  # Select devops-infrastructure

# Alternative: Direct installation
instructionkit install terraform-best-practices \
  --repo https://github.com/troylar/instructionkit-templates
```

### Manage Your Library

```bash
# View downloaded repositories
instructionkit list library

# Update all repositories to latest versions
instructionkit update --all

# Remove a repository from your library
instructionkit delete instructionkit-templates
```

## How It Works

InstructionKit simplifies the workflow for managing coding instructions:

1. **Download repositories** to your local library (`~/.instructionkit/library/`)
2. **Browse and select** instructions using the interactive TUI
3. **Install to AI tools** - instructions are copied to your AI tool's configuration directory
4. **AI assistants read them** when you start coding
5. **Code quality improves** as AI follows the guidelines automatically

### Supported AI Tools

InstructionKit automatically detects and can install to:

- **Claude Code** - `.claude/instructions/`
- **Cursor** - `.cursor/instructions/`
- **Windsurf** - `.windsurf/instructions/`

Note: GitHub Copilot uses a different instruction format (`.github/copilot-instructions.md`) and may require manual setup.

## What Makes These Instructions Great

### Actionable and Specific
Not just principles, but concrete examples and patterns to follow.

### Modern Best Practices
Focuses on current industry standards and modern language features.

### Battle-Tested
Based on real-world experience and production codebases.

### Comprehensive Examples
Every guideline includes good and bad examples with explanations.

### Language-Agnostic Patterns
Cross-cutting concerns apply across all languages and frameworks.

## Contributing

We welcome contributions! Here's how:

### Adding New Instructions

1. Fork this repository
2. Create a new instruction file in `instructions/`
3. Add the instruction to `instructionkit.yaml`
4. Follow the [instruction template](docs/INSTRUCTION_TEMPLATE.md)
5. Submit a pull request

### Improving Existing Instructions

1. Fork this repository
2. Edit the instruction file
3. Test with your AI assistant
4. Submit a pull request with examples

### Instruction Quality Guidelines

Good instructions should:
- Be specific and actionable
- Include code examples (good and bad)
- Explain the "why" not just the "what"
- Focus on modern best practices
- Be concise but comprehensive
- Include "When to Apply" section

## Repository Structure

```
instructionkit-templates/
├── instructionkit.yaml              # Metadata and instruction definitions
├── instructions/                    # Instruction files
│   ├── python-best-practices.md
│   ├── typescript-best-practices.md
│   ├── terraform-best-practices.md
│   ├── javascript-best-practices.md
│   ├── go-best-practices.md
│   ├── rust-best-practices.md
│   ├── api-design-principles.md
│   ├── testing-practices.md
│   ├── git-workflow.md
│   ├── documentation-practices.md
│   └── security-best-practices.md
└── README.md                        # This file
```

## Real-World Impact

Teams using these instructions report:

- **Faster code reviews** - Less back-and-forth on style and patterns
- **Fewer bugs** - AI generates more defensive, error-handling code
- **Better consistency** - Unified patterns across team members
- **Faster onboarding** - New team members get AI guidance automatically
- **Higher quality** - AI writes more maintainable, production-ready code

## Examples

### Before InstructionKit

```python
# AI generates basic code without best practices
def get_user(id):
    user = db.query("SELECT * FROM users WHERE id = " + id)
    return user
```

### After Installing Instructions

```python
# AI generates production-ready code following best practices
async def get_user(user_id: str) -> Optional[User]:
    """
    Retrieve user by ID from database.

    Args:
        user_id: Unique identifier for the user

    Returns:
        User object if found, None otherwise

    Raises:
        DatabaseError: If database query fails
    """
    try:
        # Parameterized query prevents SQL injection
        query = "SELECT * FROM users WHERE id = $1"
        result = await db.fetch_one(query, user_id)

        if not result:
            return None

        return User(**result)
    except Exception as e:
        logger.error(f"Failed to fetch user {user_id}: {e}")
        raise DatabaseError(f"Database query failed: {e}") from e
```

## Updating Instructions

Keep your instructions up-to-date:

```bash
# Update all repositories in your library
instructionkit update --all

# Then reinstall using the TUI
instructionkit install
```

## Uninstalling

Instructions can be removed through the InstructionKit TUI or by directly deleting the instruction files from your AI tool's configuration directories:

- Claude Code: `.claude/instructions/`
- Cursor: `.cursor/instructions/`
- Windsurf: `.windsurf/instructions/`

To remove the entire repository from your library:

```bash
instructionkit delete instructionkit-templates
```

## FAQ

### Q: What is InstructionKit?
**A:** InstructionKit is a CLI tool that manages coding instructions for AI assistants. It provides an interactive terminal interface to browse, install, and manage instruction templates across different AI tools. Learn more at [https://github.com/troylar/instructionkit](https://github.com/troylar/instructionkit)

### Q: Do I need to install all instructions?
**A:** No! Install only what you need. Most developers start with their primary language + testing + security. The interactive TUI makes it easy to select just the instructions you want.

### Q: Can I customize instructions for my team?
**A:** Yes! Fork this repository, modify the instructions, and add your fork to InstructionKit using `instructionkit download --repo https://github.com/yourorg/your-fork`

### Q: Will this slow down my AI assistant?
**A:** No. Instructions are loaded once when you start coding. There's no performance impact.

### Q: Can I use this with multiple AI tools?
**A:** Yes! InstructionKit can install to multiple AI tools simultaneously. Select your target tools in the interactive TUI.

### Q: How often are instructions updated?
**A:** We update instructions as language features and best practices evolve. Use `instructionkit update --all` to fetch the latest versions from your library.

## Support

- **Issues**: [GitHub Issues](https://github.com/troylar/instructionkit-templates/issues)
- **Discussions**: [GitHub Discussions](https://github.com/troylar/instructionkit-templates/discussions)
- **InstructionKit Docs**: [https://github.com/troylar/instructionkit](https://github.com/troylar/instructionkit)

## License

MIT License - feel free to use in personal and commercial projects.

## Acknowledgments

Built by the community, for the community. Special thanks to all contributors who help maintain and improve these instructions.

---

**Made with ❤️ for better AI-assisted coding**
