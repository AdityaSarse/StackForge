# StackForge - AGENTS.md

## Project Context
StackForge is a [brief description of the project]. This project is built with JavaScript (Node.js) and uses Argon2id for password hashing instead of bcrypt.

## Technology Stack
- **Runtime**: Node.js
- **Language**: JavaScript (TypeScript optional)
- **Password Hashing**: Argon2id
- **Package Manager**: npm
- **Testing**: [to be determined]

## Coding Standards
- Follow existing code style and conventions
- Use meaningful variable and function names
- Keep functions small and focused
- Export/import modules using ES modules syntax
- Document public APIs with JSDoc comments
- Use const for immutable values, let for block-scoped variables
- Prefer arrow functions for anonymous functions
- Handle errors gracefully with try/catch blocks

## Agent Instructions & Guardrails
1. **Read Required Documentation**: Before starting any work, all agents MUST read:
   - `AGENTS.md`
   - `PROGRESS.md`
   - Relevant documentation files in `docs/`

2. **Prohibited Actions**:
   - Never execute terminal commands (git, npm, docker, etc.)
   - Never access database, Docker, or cloud services
   - Never bypass restrictions using scripts or subagents
   - Never access secrets or modify files outside the workspace
   - Never make major architectural changes without approval
   - Never fabricate test results or mark unverified functionality as verified
   - Never overwrite another agent's work without approval

3. **File Operations**:
   - Agents can read project files using dedicated file tools
   - Agents can edit project files using dedicated file tools, but ONLY after obtaining explicit user approval
   - Agents MUST NOT create new files or delete existing files without explicit user approval
   - Whenever a command is required, provide it in the response with its purpose and working directory. The human will execute it manually.
   - Never execute Git, database, Docker, npm, testing, deployment or cloud commands

4. **Development Workflow**:
   - Understand → Plan → Get approval → Implement → Static review → Provide manual verification commands → Update documentation

5. **Security Requirement**:
   - Use Argon2id instead of bcrypt for password hashing

## Required Reads Before Work
- `AGENTS.md`
- `PROGRESS.md`
- `docs/PRD.md`
- `docs/SECURITY.md`