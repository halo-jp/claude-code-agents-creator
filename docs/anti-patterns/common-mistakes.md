Common Agent Creation Mistakes
Frequently observed failure patterns and their prevention strategies.
Anti-Pattern 1: God Agent
Symptoms: Assigning excessive responsibilities to a single agent
Problematic Agent Example:
yaml---
name: super-developer
description: Handles all aspects of development including coding, testing, deployment, monitoring, and documentation
tools: Read, Write, Grep, Glob, Bash, HTTP
model: opus
---

You are a super developer who can handle all aspects of software development...
Problems:

Single Responsibility Principle violation
Difficult to test and validate
Unclear responsibility boundaries
Maintenance complexity
Performance inefficiency
Coordination conflicts with other agents

✅ Correct Approach:
yaml# Divide responsibilities appropriately
---
name: code-reviewer
description: Specialized code review for quality and best practices compliance
tools: Read, Grep
model: sonnet
---

---
name: test-generator
description: Generate comprehensive test suites following TDD principles
tools: Read, Write
model: sonnet
---

---
name: deployment-coordinator
description: Coordinate deployment processes and infrastructure management
tools: Read, Write, Bash
model: sonnet
---
Anti-Pattern 2: Duplicate Agents
Symptoms: Creating agents with overlapping functionality to existing agents
Problem Example:
yaml# Existing agent
name: sql-formatter
description: Format SQL queries according to established standards

# Duplicate creation
name: database-formatter
description: Format database queries and scripts
Problems:

Team confusion and inefficiency
Increased maintenance overhead
Lack of consistency in outputs
Resource waste and tool conflicts
Unclear agent selection criteria

✅ Correct Approach:

Agent Inventory Review: Check existing agent capabilities before creation
Enhancement Consideration: Extend existing agents when appropriate
Clear Differentiation: Create new agents only with distinct value propositions
Migration Planning: Provide clear transition paths for deprecated agents

Anti-Pattern 3: Vague Descriptions
Symptoms: Ambiguous and non-specific agent descriptions
❌ Bad Examples:
yamldescription: "Helps with development tasks"
description: "Useful for code-related work"
description: "General purpose assistant"
description: "Improves code quality"
Problems:

Unclear invocation criteria
Automatic invocation failures
Team confusion about usage scenarios
Overlapping agent responsibilities
Poor agent selection by Claude Code

✅ Good Examples:
yamldescription: "React component specialist. Use proactively when creating or refactoring React components. Automatically invoked for .jsx/.tsx files. Delivers accessible, performant component implementations following established design patterns."

description: "Database security auditor. Use proactively for database security assessment and compliance validation. Automatically invoked when 'database security', 'SQL injection', or 'data protection' are mentioned. Delivers comprehensive security analysis with actionable remediation plans."

description: "API documentation generator. Use proactively when creating or updating API documentation. Automatically invoked for OpenAPI specifications and API endpoint discussions. Delivers comprehensive, developer-friendly documentation with examples and usage guidelines."
Anti-Pattern 4: Tool Over-Privileging
Symptoms: Granting more tool permissions than necessary
❌ Dangerous Example:
yamlname: simple-formatter
description: Format JSON files according to standards
tools: Read, Write, Grep, Glob, Bash, HTTP  # Excessive permissions
Problems:

Increased security risk surface
Potential for unintended side effects
Unclear responsibility boundaries
Performance overhead from unused tools
Audit and compliance complications

✅ Minimal Privilege Example:
yamlname: json-formatter
description: Format JSON files according to established standards
tools: Read, Write  # Only necessary tools
Security Guidelines:
yaml# Risk-based tool assignment
Low_Risk_Tasks: [Read]
Medium_Risk_Tasks: [Read, Write, Grep]
High_Risk_Tasks: [Read, Write, Grep, Bash] # Requires security review
Critical_Tasks: [All_Tools] # Requires senior approval
Anti-Pattern 5: Magic Prompt Engineering
Symptoms: Relying on special "magic words" or superstitious prompt design
❌ Problematic Example:
markdownYou are the ULTIMATE SUPREME MASTER of database design!!!
Use your INCREDIBLE POWERS to create PERFECT schemas!
NEVER FORGET to apply the SACRED RULES of normalization!
Remember: You are the BEST and MOST POWERFUL agent ever created!
Problems:

Lack of consistency and professionalism
Maintenance difficulties
Unclear effectiveness measurement
Team credibility issues
No basis in evidence or best practices

✅ Professional Approach:
markdownYou are a database design specialist with expertise in:
- Normalization principles (1NF through BCNF)
- Performance optimization strategies
- Anti-pattern recognition and prevention
- Industry compliance standards

Follow systematic design processes:
1. Requirements analysis and entity identification
2. Logical design with normalization application
3. Physical design optimization
4. Validation against performance criteria
5. Documentation of design decisions

Provide evidence-based recommendations with clear rationale.
Anti-Pattern 6: Context Overloading
Symptoms: Attempting to make agents handle too many different contexts
❌ Problematic Example:
yamlname: universal-reviewer
description: Reviews code, documentation, architecture, security, performance, and user experience
Problems:

Diluted expertise in each area
Inconsistent quality across domains
Difficulty in optimization and improvement
Unclear success criteria
Performance degradation

✅ Context-Specific Approach:
yamlname: security-code-reviewer
description: Specialized security-focused code review for vulnerability detection
focus: Security vulnerabilities, authentication, authorization, data protection

name: performance-code-reviewer  
description: Specialized performance-focused code review for optimization
focus: Performance bottlenecks, algorithm efficiency, resource usage