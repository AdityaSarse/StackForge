# StackForge - Decisions Document

## Technical Decisions

### 1. Language Stack
- **JavaScript only**: Selected to minimize complexity and focus on core functionality
- **Node.js runtime**: Chosen for event-driven, non-blocking I/O

### 2. Password Hashing
- **Argon2id**: Selected over bcrypt for better resistance against GPU-based attacks
- **No bcrypt**: Explicitly avoiding bcrypt per project requirements

### 3. Documentation-First Approach
- All documentation created before application development
- AGENTS.md and PROGRESS.md establish agent guardrails and progress tracking