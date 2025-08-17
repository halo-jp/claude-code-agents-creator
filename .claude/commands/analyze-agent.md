---
description: Analyze existing agents for quality, optimization opportunities, and best practice compliance
allowed-tools: Read, Grep, Glob
---

# Agent Analysis Workflow

Analyze existing agents and provide improvement recommendations.

## Analysis Categories

### 1. Structural Analysis
- YAML frontmatter completeness
- Required field existence verification
- Naming convention compliance

### 2. Design Quality Analysis
- Single responsibility principle adherence
- Role boundary clarity
- Tool permission appropriateness
- Invocation condition specificity

### 3. Implementation Quality Analysis
- System prompt detail level
- Error handling inclusion
- Example abundance
- Quality standard clarity

### 4. Coordination Analysis
- Integration patterns with other agents
- Duplicate functionality identification
- Coordination optimization opportunities

### 5. Performance Analysis
- Model selection appropriateness
- Tool usage efficiency
- Response quality

## Analysis Target
Specify agent name or path as argument: `/analyze-agent code-reviewer`

## Output Format
- Current status evaluation (Score: 0-100)
- Problem identification
- Specific improvement recommendations
- Optimized agent proposal

Analysis target agent: $ARGUMENTS