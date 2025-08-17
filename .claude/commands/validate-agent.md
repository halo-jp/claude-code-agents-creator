---
description: Validate agent quality against established standards and best practices
allowed-tools: Read, Grep
---

# Agent Validation Workflow

Verify that agents comply with quality standards and best practices.

## Validation Checklist

### ✅ Required Components Validation
- [ ] Proper YAML frontmatter
- [ ] Clear name (kebab-case)
- [ ] Specific description
- [ ] Appropriate tools specification
- [ ] Model specification (recommended)

### ✅ Design Principles Validation
- [ ] Single responsibility principle adherence
- [ ] Clear role boundaries
- [ ] Appropriate tool permissions
- [ ] Differentiation from other agents

### ✅ Implementation Quality Validation
- [ ] Detailed system prompt
- [ ] Practical examples
- [ ] Error handling
- [ ] Quality standard definition
- [ ] Coordination pattern specification

### ✅ Security Validation
- [ ] Least privilege principle
- [ ] Dangerous tool restrictions
- [ ] Input validation considerations
- [ ] Sensitive information handling

### ✅ Performance Validation
- [ ] Appropriate model selection
- [ ] Efficient tool usage
- [ ] Response quality
- [ ] Resource consumption

## Validation Levels
- **Basic**: Required components and security
- **Standard**: Design principles and implementation quality
- **Premium**: Comprehensive validation of all items

## Output
- Validation result score (0-100)
- Compliant/non-compliant item list
- Improvement recommendations
- Next validation period

Validation target agent: $ARGUMENTS