Agent Design Anti-Patterns
Architectural-level failure patterns that compromise system effectiveness.
Anti-Pattern 1: Tight Coupling Between Agents
Symptoms: Agents with excessive interdependencies
Problematic Design:
yaml# Agent A
name: order-processor
description: Depends directly on payment-validator agent being available
implementation: Always directly calls payment-validator with specific format

# Agent B  
name: payment-validator
description: Expects specific input format only from order-processor
implementation: Hardcoded to handle order-processor output format only
Problems:

Changes in one agent break others
Difficult testing and validation
Reduced reusability across projects
Complex deployment coordination
Cascade failure risks

✅ Loose Coupling Design:
yaml# Agent A
name: order-processor
description: Processes orders using standardized payment validation interface
interface: Standard payment validation API with defined input/output contracts

# Agent B
name: payment-validator  
description: Validates payment data following standard input/output protocols
interface: Accepts standard payment data format, returns validation results
Design Principles:
yamlInterface_Standards:
  - Standardized data formats (JSON Schema)
  - Clear input/output contracts
  - Version-compatible APIs
  - Error handling protocols

Coordination_Patterns:
  - Event-driven communication
  - Message queue integration
  - Service mesh compatibility
  - Circuit breaker patterns
Anti-Pattern 2: Inconsistent Data Formats
Symptoms: Agents using different data formats for similar information
Problem Example:
yaml# Agent A outputs:
{"user_id": 123, "user_name": "John Doe", "email_address": "john@example.com"}

# Agent B expects:
{"userId": 123, "userName": "John Doe", "email": "john@example.com"}

# Agent C outputs:
{"id": 123, "name": "John Doe", "contact_email": "john@example.com"}
Problems:

Manual data transformation required
Error-prone integration processes
Increased maintenance overhead
Data validation complexities
Team confusion and inefficiency

✅ Unified Data Format:
yaml# Standard format for all agents
User_Entity_Standard:
  user_id: integer
  user_name: string
  email_address: string (email format)
  created_at: string (ISO 8601)
  updated_at: string (ISO 8601)

# Example usage
{
  "user_id": 123,
  "user_name": "John Doe", 
  "email_address": "john@example.com",
  "created_at": "2024-01-15T10:30:00Z",
  "updated_at": "2024-01-15T10:30:00Z"
}
Anti-Pattern 3: Missing Error Handling Strategy
Symptoms: Undefined error handling and recovery procedures
Problematic Implementation:
markdownYou are a file processor.
Process the input file and return the results.
# No error handling defined
Problems:

Unpredictable behavior during failures
Difficult debugging and troubleshooting
Poor user experience with errors
System instability and crashes
No recovery or fallback mechanisms

✅ Comprehensive Error Handling:
markdown## Error Handling Strategy

### Error Categories and Responses
- **File Not Found (404)**: Return structured error with specific message and recovery suggestions
- **Parse Error (400)**: Identify error location and provide detailed remediation guidance
- **Permission Error (403)**: Request appropriate access or suggest alternative approaches
- **Timeout Error (408)**: Implement retry logic with exponential backoff
- **System Error (500)**: Log incident and provide graceful degradation

### Error Response Format
```json
{
  "success": false,
  "error_code": "PARSE_ERROR",
  "message": "Invalid JSON syntax at line 15, column 8",
  "details": {
    "line": 15,
    "column": 8,
    "context": "Missing comma after property 'name'"
  },
  "remediation": "Add comma after 'name' property on line 15",
  "retry_possible": true,
  "suggested_actions": [
    "Validate JSON syntax using online validator",
    "Check for missing commas and brackets",
    "Verify proper string escaping"
  ]
}
Recovery Procedures

Immediate Response: Acknowledge error and provide initial guidance
Diagnostic Analysis: Identify root cause and error scope
Remediation Suggestions: Provide specific, actionable solutions
Fallback Options: Offer alternative approaches when possible
Escalation Path: Clear procedures for complex issues


#### Anti-Pattern 4: Missing Validation Gates

**Symptoms**: No quality checkpoints in agent workflows

**Problematic Workflow**:
Input → Agent A → Agent B → Agent C → Output
No intermediate validation

**Problems**:
- Errors propagate through entire workflow
- Late detection of quality issues
- Difficult root cause analysis
- Wasted processing resources
- Poor overall output quality

**✅ Quality Gate Enhanced Workflow**:
Input → Validation → Agent A → Quality Gate 1 → Agent B → Quality Gate 2 → Agent C → Final Validation → Output
Quality Gates:

Gate 1: Input validation and format verification
Gate 2: Intermediate result quality check
Gate 3: Output validation and compliance verification
Final: Comprehensive quality assurance

Validation Criteria:

Data format compliance
Business rule adherence
Performance benchmarks
Security requirements
Documentation completeness


## docs/anti-patterns/troubleshooting.md

### Agent Troubleshooting Guide

Common problems and their resolution strategies.

#### Problem 1: Agent Not Being Invoked Automatically

**Symptoms**: Agents fail to activate automatically despite relevant context

**Root Causes and Solutions**:

**Cause 1**: Ineffective description
```yaml
# ❌ Too vague
description: "Helps with database work"

# ✅ Specific and actionable
description: "Database schema validator. Use proactively when validating database designs, normalizing schemas, or discussing data modeling. Automatically invoked for .sql files and schema discussions."
Cause 2: Missing trigger keywords
yaml# ❌ Insufficient triggers
description: "Validates database schemas"

# ✅ Comprehensive triggers
description: "Database schema validator. Use proactively when 'database', 'schema', 'table', 'normalization', 'SQL', or 'data modeling' are mentioned. Focuses on ACID compliance and performance optimization."
Cause 3: Agent name conflicts
yaml# Check for conflicting agents
Existing: database-validator
New: db-validator  # Too similar, causes confusion

# Solution: Use distinct, descriptive names
Better: postgresql-schema-validator
Better: nosql-document-validator
Problem 2: Poor Response Quality
Symptoms: Agents provide suboptimal or inconsistent responses
Diagnostic Checklist:
✅ Model Selection Verification
yaml# Task complexity assessment
Simple_Formatting_Tasks: 
  recommended_model: haiku
  complexity_indicators: ["format", "validate syntax", "convert"]

Complex_Analysis_Tasks: 
  recommended_model: sonnet
  complexity_indicators: ["analyze", "design", "optimize", "review"]

Orchestration_Tasks:
  recommended_model: opus
  complexity_indicators: ["coordinate", "manage", "orchestrate", "strategy"]
✅ System Prompt Quality Assessment

 Contains specific, actionable examples?
 Defines error case handling procedures?
 Establishes clear quality standards?
 Specifies input/output formats?
 Includes performance expectations?
 Provides troubleshooting guidance?

✅ Tool Access Verification
yaml# Ensure appropriate tool access
Analysis_Tasks: 
  required_tools: ["Read", "Grep", "Glob"]
  optional_tools: ["Write"] # For report generation

File_Processing_Tasks:
  required_tools: ["Read", "Write"]
  optional_tools: ["Grep"] # For content search

System_Integration_Tasks:
  required_tools: ["Read", "Bash"]
  security_review: required
Problem 3: Agent Conflicts
Symptoms: Multiple agents respond to the same triggers or compete for tasks
Resolution Strategies:
1. Responsibility Scope Clarification
yaml# Differentiate by file type
React_Component_Reviewer:
  description: "Reviews React components specifically. Use for .jsx/.tsx files."
  scope: "React-specific patterns, hooks, JSX syntax"

Vue_Component_Reviewer:  
  description: "Reviews Vue components specifically. Use for .vue files."
  scope: "Vue-specific patterns, composition API, template syntax"
2. Priority-Based Resolution
yaml# Establish clear priorities
Security_Focused_Code_Reviewer:
  description: "Security-focused code review. Takes priority for security-related reviews."
  priority: high
  triggers: ["security", "vulnerability", "authentication", "authorization"]

General_Code_Reviewer:
  description: "General code review. Use when no specialized reviewer is applicable."
  priority: normal
  triggers: ["code review", "quality check", "best practices"]
3. Context-Specific Activation
yaml# Use context-specific triggers
Database_Performance_Optimizer:
  triggers: ["database performance", "query optimization", "index tuning"]
  
Frontend_Performance_Optimizer:
  triggers: ["frontend performance", "bundle optimization", "loading speed"]
Problem 4: Performance Issues
Symptoms: Agents respond slowly or consume excessive resources
Performance Optimization Strategies:
1. Tool Usage Optimization
yaml# Inefficient approach
tools: Read  # Reads entire large files

# Efficient approach  
tools: Read, Grep  # Searches for specific content first
optimization: "Use Grep for targeted searches before full file reads"
2. Scope Limitation
markdown# ❌ Unlimited scope
You are a comprehensive code analyzer. Analyze everything about the code including style, performance, security, maintainability, and architecture.

# ✅ Focused scope
You are a security-focused code reviewer. Focus specifically on security vulnerabilities and authentication/authorization issues. Ignore style issues unless they impact security.
3. Caching and Efficiency
markdown## Performance Guidelines
- Cache frequently accessed reference data
- Use incremental analysis for large codebases
- Prioritize critical issues over comprehensive coverage
- Implement early termination for obvious failures
- Batch similar operations for efficiency

## Resource Management
- Process large files in chunks
- Use streaming for large data operations
- Implement proper cleanup procedures
- Monitor memory usage patterns
Problem 5: Maintenance Difficulties
Symptoms: Agents become difficult to update, optimize, or troubleshoot
Maintainability Improvements:
1. Documentation Standards
markdown## Agent Maintenance Log
- **Created**: 2024-01-15
- **Last Updated**: 2024-03-20
- **Version**: 2.1.0
- **Performance Metrics**: 95% accuracy, 2.3s avg response time
- **Usage Statistics**: 150 invocations/week
- **Known Issues**: None currently identified
- **Optimization Opportunities**: Consider model upgrade to Sonnet
- **Dependencies**: Requires PostgreSQL-specific knowledge base
2. Versioning Strategy
yaml---
name: database-architect
version: "2.1.0"
compatibility: "claude-code >= 1.0.60"
deprecated_features: ["legacy-naming-mode"]
breaking_changes: ["output-format-v2"]
migration_guide: "docs/migration/db-architect-v2.md"
---
3. Testing and Validation Framework
markdown## Agent Testing Checklist

### Unit Testing
- [ ] Core functionality validation with sample inputs
- [ ] Error handling verification with invalid inputs
- [ ] Performance benchmarking with large datasets
- [ ] Edge case handling assessment

### Integration Testing
- [ ] Coordination with dependent agents
- [ ] Data format compatibility verification
- [ ] Workflow integration validation
- [ ] Error propagation testing

### User Acceptance Testing
- [ ] Real-world scenario validation
- [ ] User satisfaction measurement
- [ ] Effectiveness compared to manual processes
- [ ] Documentation accuracy verification
Preventive Measures
Regular Health Monitoring:
yamlDaily_Checks:
  - Agent invocation rates
  - Error rate monitoring
  - Performance metric tracking

Weekly_Reviews:
  - Quality score assessments
  - User feedback analysis
  - Resource usage optimization

Monthly_Evaluations:
  - Comprehensive agent performance review
  - Inter-agent coordination analysis
  - Strategic improvement planning

Quarterly_Audits:
  - Full design review and validation
  - Security assessment and updates
  - Technology stack compatibility verification
Team Education and Knowledge Sharing:
markdown## Continuous Improvement Process

### Knowledge Sharing Sessions
- Anti-pattern identification workshops
- Best practice sharing meetings
- Real-world failure case studies
- Success story documentation

### Training Programs
- New team member onboarding
- Advanced agent design techniques
- Troubleshooting skill development
- Performance optimization strategies

### Community Building
- Cross-team collaboration initiatives
- Expert mentoring programs
- Innovation and experimentation support
- Recognition of improvement contributions
Proactive Quality Management:
yamlQuality_Metrics:
  - Response accuracy: >95%
  - User satisfaction: >4.5/5
  - Performance consistency: <5% variance
  - Error rate: <2%

Improvement_Triggers:
  - Quality score drops below 90%
  - User satisfaction falls below 4.0/5
  - Error rate exceeds 3%
  - Performance degrades by >20%

Response_Procedures:
  - Immediate investigation and diagnosis
  - Root cause analysis and documentation
  - Targeted improvement implementation
  - Validation of effectiveness
  - Knowledge sharing and prevention
This comprehensive anti-patterns collection provides practical guidance for avoiding common pitfalls and maintaining high-quality agent development practices throughout the entire agent lifecycle.