# StackForge - Handoff Context

## For Future Agents

### Project State
- Initial documentation completed
- No application code written yet
- All decisions documented in DECISIONS.md

### Key Files to Understand
- `AGENTS.md` - Agent guardrails and instructions
- `PROGRESS.md` - Current progress and pending tasks
- `docs/PRD.md` - Product requirements
- `docs/ARCHITECTURE.md` - System architecture
- `docs/DECISIONS.md` - Technical decisions

### Development Context
- JavaScript only stack
- Argon2id for password hashing
- Documentation-first approach

### Known Constraints
- No bcrypt usage (Argon2id required)
- Must follow existing PRD
- Agent guardrails in AGENTS.md must be respected