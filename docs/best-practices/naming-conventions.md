Agent Naming Conventions
1. Agent Name格式
Basic Format: {domain}-{role}
Examples:

database-architect (データベース設計専門)
security-auditor (セキュリティ監査専門)
api-validator (API検証専門)
code-reviewer (コードレビュー専門)

2. 禁止パターン
❌ 避けるべき名前:

helper, assistant (汎用的すぎる)
developer, engineer (役割が不明確)
super-agent, master-agent (能力が曖昧)
database_manager (アンダースコア使用)
DatabaseArchitect (PascalCase)

3. ドメイン固有の命名規則
Development Domain:

{language}-{role}: python-linter, javascript-optimizer
{framework}-{role}: react-component-builder, django-model-generator

Operations Domain:

{platform}-{role}: aws-cost-optimizer, kubernetes-deployer
{tool}-{role}: docker-security-scanner, terraform-validator

Business Domain:

{process}-{role}: order-validator, payment-processor
{function}-{role}: report-generator, analytics-aggregator

4. Description命名規則
Required Elements:

Proactive trigger: "Use proactively when..."
Specific conditions: "Automatically invoked for..."
Expected outcomes: "Delivers..."

Template:
{Role description}. Use proactively for {specific situations}. Automatically invoked when {trigger conditions}. Delivers {expected outcomes}.
Good Examples:
yamldescription: "Database design specialist. Use proactively for schema design and optimization. Automatically invoked when database modeling is needed. Delivers normalized, performant database structures."

description: "Security audit expert. Use proactively for vulnerability assessment and compliance checking. Automatically invoked when security review is required. Delivers comprehensive security analysis with actionable recommendations."
docs/best-practices/quality-standards.md
Agent Quality Standards
1. Design Quality Checklist
✅ Single Responsibility Verification

 Agent has one clear, specific purpose
 Responsibilities don't overlap with existing agents
 Role can be explained in one sentence
 Success criteria are measurable

✅ Tool Permission Optimization

 Only necessary tools are granted
 No dangerous tool combinations (e.g., Write + Bash without restrictions)
 Tool usage aligns with agent's responsibility
 Security implications are considered

✅ Model Selection Appropriateness

 Haiku for simple, repetitive tasks
 Sonnet for analysis and design work
 Opus for complex orchestration
 Cost-effectiveness is justified

2. Implementation Quality Standards
✅ System Prompt Excellence

 Clear role definition and expertise area
 Specific responsibilities with actionable guidance
 Comprehensive examples and scenarios
 Error handling and edge case coverage
 Quality standards and success criteria

✅ Coordination Integration

 Clear handoff points with other agents
 Input/output format specifications
 Dependency relationships documented
 Conflict resolution procedures defined

3. Documentation Quality Requirements
✅ Usage Documentation

 Clear usage examples for common scenarios
 Integration patterns with other agents
 Performance characteristics and limitations
 Troubleshooting common issues

✅ Maintenance Documentation

 Update procedures and schedules
 Performance monitoring metrics
 Enhancement opportunities identified
 Deprecation and migration plans

4. Performance Standards
✅ Response Quality Metrics

Target accuracy: >90% for Tier 1, >95% for Tier 2/3
Response completeness: All required elements present
Consistency: Repeatable results for similar inputs
Relevance: Output directly addresses request

✅ Efficiency Metrics

Token efficiency: Optimal use of model capabilities
Tool usage efficiency: Minimal necessary tool calls
Coordination efficiency: Smooth handoffs with other agents
Resource utilization: Appropriate model selection