# InstructionKit Community Templates

> Comprehensive coding instructions for modern software development

A curated collection of high-quality, actionable coding instructions for AI assistants. These instructions guide AI tools like Claude Code, Cursor, GitHub Copilot, and Windsurf to write better code following industry best practices.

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

Install [InstructionKit](https://github.com/troylar/instructionkit):

```bash
pip install instructionkit
```

### Install Instructions

#### From GitHub (Recommended)

```bash
# Install a specific language instruction
inskit install python-best-practices --repo https://github.com/troylar/instructionkit-templates

# Install a bundle (multiple related instructions)
inskit install python-fullstack --bundle --repo https://github.com/troylar/instructionkit-templates

# Install globally (available in all projects)
inskit install typescript-best-practices --repo https://github.com/troylar/instructionkit-templates --scope global
```

#### From Local Clone

```bash
# Clone the repository
git clone https://github.com/troylar/instructionkit-templates.git
cd instructionkit-templates

# List available instructions
inskit list available --repo .

# Install from local repository
inskit install python-best-practices --repo . --scope project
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
# Install Python best practices
inskit install python-best-practices --repo https://github.com/troylar/instructionkit-templates

# Or install the full bundle
inskit install python-fullstack --bundle --repo https://github.com/troylar/instructionkit-templates
```

### Install Frontend Development Stack

```bash
# TypeScript + JavaScript + Testing
inskit install typescript-fullstack --bundle --repo https://github.com/troylar/instructionkit-templates
```

### Install DevOps Stack

```bash
# Terraform + Git + Security + Documentation
inskit install devops-infrastructure --bundle --repo https://github.com/troylar/instructionkit-templates
```

### Verify Installation

```bash
# List installed instructions
inskit list installed

# View installed instruction content
inskit show python-best-practices
```

## How It Works

When you install instructions with InstructionKit:

1. **Instructions are copied** to your AI tool's configuration directory
2. **AI assistants read them** when you start coding
3. **Code quality improves** as AI follows the guidelines automatically
4. **Consistency increases** across your team and projects

### Supported AI Tools

- **Claude Code** - `.claude/instructions/`
- **Cursor** - `.cursor/instructions/`
- **GitHub Copilot** - `.github/copilot-instructions.md`
- **Windsurf** - `.windsurf/instructions/`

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
# Update to latest version
inskit update python-best-practices --repo https://github.com/troylar/instructionkit-templates

# Or reinstall
inskit uninstall python-best-practices
inskit install python-best-practices --repo https://github.com/troylar/instructionkit-templates
```

## Uninstalling

```bash
# Uninstall a specific instruction
inskit uninstall python-best-practices

# Uninstall all instructions from this repo
inskit list installed | grep instructionkit-templates | xargs inskit uninstall
```

## FAQ

### Q: Do I need to install all instructions?
**A:** No! Install only what you need. Most developers start with their primary language + testing + security.

### Q: Can I customize instructions for my team?
**A:** Yes! Fork this repository, modify the instructions, and point InstructionKit to your fork.

### Q: Will this slow down my AI assistant?
**A:** No. Instructions are loaded once when you start coding. There's no performance impact.

### Q: Can I use this with multiple AI tools?
**A:** Yes! InstructionKit can install to multiple AI tools simultaneously.

### Q: How often are instructions updated?
**A:** We update instructions as language features and best practices evolve. Watch the repository for updates.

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
