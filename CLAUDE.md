# CLAUDE.md

This file provides guidance to AI assistants (Claude Code and others) working in this repository.

## Repository Overview

**Owner:** Hafizuddin (hafizsrs)
**Repository:** hafizsrs/hafizuddin
**Purpose:** Personal repository — may contain portfolio projects, experiments, scripts, or a personal site.

This repository was initialized empty. As content is added, update this file to reflect the actual structure.

---

## Git Workflow

### Branch Strategy

- `main` — stable, production-ready code
- `claude/<description>-<id>` — AI-assisted feature/task branches
- `feature/<description>` — human-authored feature branches
- `fix/<description>` — bug fix branches

### Active Development Branch

When working on AI-assisted tasks, always develop on the branch specified in the session instructions (e.g., `claude/claude-md-docs-HTwSg`). Never push directly to `main` without explicit permission.

### Commit Conventions

Follow conventional commits format:

```
<type>(<scope>): <short summary>

<optional body>
```

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

**Examples:**
```
docs: add CLAUDE.md with initial repository conventions
feat(auth): add JWT-based login flow
fix(ui): correct button alignment on mobile
```

- Keep the subject line under 72 characters
- Use present tense ("add feature" not "added feature")
- Reference issue numbers in the body when applicable

### Push Protocol

```bash
git push -u origin <branch-name>
```

Retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s) on network failures. Do **not** force-push to `main`.

---

## Project Structure (To Be Updated)

As the project grows, document its structure here. Example template:

```
/
├── CLAUDE.md           # This file
├── README.md           # Project overview for humans
├── src/                # Source code
├── tests/              # Test files
├── docs/               # Additional documentation
└── .github/            # GitHub Actions, issue templates
```

Update this section whenever new top-level directories or major modules are added.

---

## Development Setup

Document setup steps here as the project evolves. Template:

```bash
# Clone the repository
git clone https://github.com/hafizsrs/hafizuddin.git
cd hafizuddin

# Install dependencies (update based on actual stack)
# npm install      # for Node.js
# pip install -r requirements.txt  # for Python
# etc.

# Run tests
# npm test / pytest / etc.

# Start development server
# npm run dev / python manage.py runserver / etc.
```

---

## Code Style & Conventions

### General

- Prefer clarity over cleverness
- Write self-documenting code with meaningful variable/function names
- Comments only when the **why** is non-obvious — not to explain **what** the code does
- No multi-line comment blocks; one short line maximum per comment
- No trailing whitespace; files should end with a single newline

### Language-Specific (Update as stack is defined)

Add language-specific linting/formatting rules here once the technology stack is established. For example:

- **JavaScript/TypeScript:** ESLint + Prettier
- **Python:** Black + isort + Flake8
- **CSS/SCSS:** Stylelint

---

## Testing

Document the test strategy here as tests are added:

- Unit tests: `<location>`
- Integration tests: `<location>`
- How to run: `<command>`

All new features should include corresponding tests. Do not push code that breaks existing tests.

---

## Environment Variables

Never commit secrets, API keys, or credentials to the repository.

- Use `.env` files locally (add `.env` to `.gitignore`)
- Document required environment variables in a `.env.example` file
- For production, use the hosting platform's secrets/env management

---

## AI Assistant Guidelines

### Do

- Follow the branch strategy above; develop on the designated branch
- Write commit messages in conventional commit format
- Keep changes minimal and focused — fix what's asked, don't refactor beyond scope
- Update this CLAUDE.md whenever meaningful new conventions, structure, or workflows are established
- Ask the user before creating pull requests
- Confirm before any destructive git operations (force push, reset --hard, branch deletion)

### Do Not

- Push to `main` without explicit permission
- Commit `.env` files or secrets
- Add unnecessary abstractions, comments, or boilerplate beyond what the task requires
- Create documentation files unless explicitly requested
- Use emojis unless the user requests them
- Introduce dependencies without user approval

### Context for Future Sessions

- **GitHub repo scope:** `hafizsrs/hafizuddin` only
- **Default AI branch prefix:** `claude/<task>-<id>`
- **User email:** hafizuddin15-11763@diu.edu.bd (Daffodil International University)

---

## Updating This File

Keep this file current. When the project gains a defined stack, framework, or team conventions, update the relevant sections. Remove placeholder sections that no longer apply and replace them with accurate information.
