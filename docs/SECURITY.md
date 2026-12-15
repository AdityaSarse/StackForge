# StackForge - Security Document

## Security Requirements

### Password Hashing
- **Argon2id** must be used for all password hashing
- **bcrypt is explicitly NOT to be used**
- Work factor should be configured appropriately

### Data Protection
- [Encryption requirements]
- [Sensitive data handling]

### Authentication Security
- [Rate limiting]
- [Session management]
- [Input validation]

### Dependencies
- Review all third-party packages for known vulnerabilities
- Keep dependencies up to date