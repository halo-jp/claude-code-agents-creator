---
description: Create a new Claude Code subagent with guided workflow and best practices
allowed-tools: Write, Read, Grep
---

# Agent Creation Workflow

Create a new Claude Code subagent following established best practices and proven patterns.

## Process Overview
1. **Requirements Analysis**: Clarify agent purpose, responsibility scope, and target domain
2. **Design Phase**: Determine appropriate tier, tool permissions, and coordination patterns
3. **Implementation**: Generate agent files based on standard templates
4. **Validation**: Verify against quality standards checklist
5. **Documentation**: Record usage examples and best practices

## Information Gathering
Please organize the following information:

### Basic Information
- **Agent Name**: (kebab-case format)
- **Specialized Domain**: (frontend/backend/devops/security/testing/docs/etc)
- **Primary Responsibilities**: (specific task list)
- **Target Technologies**: (technology stack to be used)

### Design Requirements
- **Complexity Level**: (Tier 1/2/3)
- **Recommended Model**: (haiku/sonnet/opus)
- **Required Tools**: (minimal tool list)
- **Coordination Targets**: (other agents to collaborate with)

### Quality Requirements
- **Deliverable Format**: (expected output)
- **Quality Standards**: (evaluation methods)
- **Constraints**: (things not to do)

## Argument Usage
Specify agent name as argument: `/create-agent my-new-agent`

The system will systematically collect design information, select appropriate templates, and generate high-quality agents.

Agent creation requirements: $ARGUMENTS