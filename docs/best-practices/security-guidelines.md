Agent Security Guidelines
1. Tool Access Security
Privilege Escalation Prevention
yaml# ❌ Dangerous: Too many tools
tools: Read, Write, Grep, Glob, Bash, HTTP

# ✅ Good: Minimal necessary tools
tools: Read, Grep
Bash Tool Restrictions
yaml# ❌ Unrestricted Bash access
tools: Bash

# ✅ Restricted Bash commands
allowed-tools: Bash(git status:*), Bash(ls:*), Bash(grep:*)
2. Data Handling Security
Sensitive Information Protection

Never log passwords, API keys, or credentials
Redact sensitive data in error messages
Use secure methods for data transmission
Implement data retention policies

Input Validation Requirements

Validate all external inputs
Sanitize file paths and command arguments
Prevent injection attacks through input validation
Implement rate limiting for resource-intensive operations

3. Communication Security
Inter-Agent Communication

Use structured data formats (JSON, YAML)
Validate data received from other agents
Implement authentication for sensitive operations
Log security-relevant agent interactions

4. Audit and Compliance
Security Logging

Log all security-relevant actions
Include timestamps and agent identification
Monitor for unusual activity patterns
Implement alert mechanisms for security violations

Regular Security Reviews

Quarterly agent permission audits
Annual security architecture reviews
Vulnerability assessments for high-privilege agents
Incident response procedures for security breaches