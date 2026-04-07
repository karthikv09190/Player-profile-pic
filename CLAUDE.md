# CLAUDE.md — Player Profile Pic

This file provides context and conventions for AI assistants (Claude Code and others) working in this repository.

---

## Project Overview

**Repository:** `karthikv09190/Player-profile-pic`
**Purpose:** Managing player profile pictures — likely upload, storage, retrieval, and display of profile images for players in a game or sports application.

> **Note:** This repository is in its initial state. No source code has been committed yet. As code is added, this file should be updated to reflect the actual implementation.

---

## Repository State

- **Status:** Newly initialized, no source files committed
- **Primary branch:** `main` (or `master`) — to be established on first commit
- **Development branch convention:** `claude/<feature-name>` for AI-assisted features

---

## Development Workflow

### Branching Strategy

- `main` — stable, production-ready code
- `feature/<name>` — new features
- `fix/<name>` — bug fixes
- `claude/<name>` — AI-assisted development branches

### Commit Messages

Follow conventional commits format:

```
<type>(<scope>): <short description>

[optional body]
```

Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `style`

Examples:
```
feat(upload): add profile picture upload endpoint
fix(storage): handle missing image gracefully
docs: update CLAUDE.md with API conventions
```

### Pull Requests

- Target `main` branch
- Include a description of what changed and why
- Reference any related issues

---

## Expected Architecture (to be confirmed as code is added)

Given the repository name `Player-profile-pic`, the likely components are:

### Backend (if applicable)
- Image upload endpoint (multipart/form-data)
- Image storage (local filesystem, S3, or similar cloud storage)
- Image retrieval/serving endpoint
- Player record association (linking image to player ID)

### Frontend (if applicable)
- Profile picture upload UI component
- Image preview before upload
- Display of profile picture in player profile views

### Storage Considerations
- Supported formats: JPEG, PNG, WebP
- Size limits: enforce on both client and server
- Resizing/thumbnail generation for display optimization

---

## Conventions for AI Assistants

### Code Style
- Follow the language/framework conventions already present in the codebase
- Do not introduce new dependencies without noting them in this file
- Prefer editing existing files over creating new ones
- Do not add comments or docstrings to code you didn't change

### Security
- Never store raw credentials, API keys, or secrets in source files
- Use `.env` files for secrets; ensure `.env` is in `.gitignore`
- Validate file types and sizes server-side for any upload functionality
- Sanitize filenames to prevent path traversal attacks

### Testing
- Write tests for any new functionality added
- Do not break existing tests
- Run the test suite before committing

### File Organization
- Update this `CLAUDE.md` whenever the project structure changes significantly
- Keep environment variable names documented in `.env.example`

---

## Environment Setup

Once the project is initialized, setup instructions will go here. Expected pattern:

```bash
# Install dependencies
npm install        # or: pip install -r requirements.txt / go mod download

# Configure environment
cp .env.example .env
# Edit .env with your values

# Run development server
npm run dev        # or equivalent

# Run tests
npm test           # or equivalent
```

---

## Key Files (to be populated)

| File/Directory | Purpose |
|----------------|---------|
| `CLAUDE.md` | This file — AI assistant guidance |
| `.env.example` | Environment variable template |
| `src/` or `app/` | Main application source |
| `tests/` | Test suite |
| `README.md` | End-user documentation |

---

## Updating This File

This file should be updated when:
- New dependencies or tools are added
- The directory structure changes
- New conventions are established
- The tech stack is finalized

Keep it accurate — stale documentation is worse than no documentation.
