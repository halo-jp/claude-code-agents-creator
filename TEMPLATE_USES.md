# エージェントテンプレートのプレースホルダー使用ガイド

## Orchestrator Agent Template のパターン定義

### Pattern 1の具体例

#### 実際の置き換え例：データベース設計ワークフロー

```markdown
### Pattern 1: Database Design Sequential Workflow
```
Database schema design workflow that ensures comprehensive analysis, design, and validation through sequential agent coordination.

Agent Flow: requirements-analyst → database-architect → schema-validator
Quality Gates: Requirements Validation, Design Review, Schema Compliance Check
Success Criteria: Schema passes 3NF validation with 95%+ performance benchmark
```
```

#### プレースホルダー対応表

| プレースホルダー | 置き換え内容 | 例 |
|------------------|-------------|-----|
| `{WORKFLOW_PATTERN_1}` | ワークフローパターン名 | `Database Design Sequential Workflow` |
| `{PATTERN_DESCRIPTION_1}` | パターンの詳細説明 | `Database schema design workflow that ensures...` |
| `{AGENT_A}` | 最初のエージェント | `requirements-analyst` |
| `{AGENT_B}` | 2番目のエージェント | `database-architect` |
| `{AGENT_C}` | 3番目のエージェント | `schema-validator` |
| `{GATE_1}` | 第1品質ゲート | `Requirements Validation` |
| `{GATE_2}` | 第2品質ゲート | `Design Review` |
| `{GATE_3}` | 第3品質ゲート | `Schema Compliance Check` |
| `{CRITERIA_1}` | 成功基準 | `Schema passes 3NF validation with 95%+ performance benchmark` |

## よくあるワークフローパターンの具体例

### Pattern 1: Sequential Workflow (順次実行)

#### セキュリティ監査ワークフロー
```markdown
### Pattern 1: Security Audit Sequential Workflow
```
Comprehensive security assessment workflow that systematically evaluates code, infrastructure, and compliance through sequential specialized agents.

Agent Flow: vulnerability-scanner → security-auditor → compliance-checker
Quality Gates: Vulnerability Assessment, Security Analysis, Compliance Validation
Success Criteria: Zero critical vulnerabilities and 100% compliance with security standards
```
```

#### フロントエンド開発ワークフロー
```markdown
### Pattern 1: Frontend Development Sequential Workflow
```
Component-driven development workflow that ensures design consistency, accessibility, and performance through sequential validation.

Agent Flow: ui-designer → react-component-builder → accessibility-validator
Quality Gates: Design Approval, Component Implementation, A11y Compliance
Success Criteria: Components meet design specs with WCAG 2.1 AA compliance and <100ms render time
```
```

### Pattern 2: Parallel Workflow (並列実行)

#### フルスタック開発ワークフロー
```markdown
### Pattern 2: Full-Stack Parallel Development
```
Parallel development workflow enabling simultaneous frontend and backend development with coordinated integration.

Agent Flow: frontend-developer + backend-developer + database-designer → integration-coordinator
Synchronization: API contract validation and data model consistency checks
Success Criteria: All components integrate seamlessly with <200ms end-to-end response time
```
```

#### マルチプラットフォーム展開ワークフロー
```markdown
### Pattern 2: Multi-Platform Deployment
```
Parallel deployment workflow that ensures consistent application delivery across multiple environments and platforms.

Agent Flow: docker-builder + kubernetes-deployer + monitoring-setup → deployment-coordinator
Synchronization: Environment configuration validation and health check coordination
Success Criteria: 99.9% deployment success rate across all target platforms
```
```

### Pattern 3: Hierarchical Workflow (階層実行)

#### プロジェクト統合管理ワークフロー
```markdown
### Pattern 3: Project Integration Management
```
Hierarchical project coordination where a supervisor agent orchestrates multiple specialized teams for complex project delivery.

Agent Hierarchy: project-orchestrator → [development-team-lead, qa-team-lead, devops-team-lead]
Coordination: Daily standup coordination and milestone tracking with escalation procedures
Success Criteria: Project delivered on time with 95%+ quality metrics and zero critical issues
```
```

## Specialized Agent Template のプレースホルダー

### 実際の置き換え例：セキュリティ監査エージェント

#### プレースホルダー対応

| プレースホルダー | 置き換え内容 | 例 |
|------------------|-------------|-----|
| `{database-agent-name}` | 実際のエージェント名 | `security-auditor` |
| `{specific-area}` | 専門分野 | `application security and vulnerability assessment` |
| `{specific-tasks}` | 具体的タスク | `security scanning, threat modeling, and compliance validation` |
| `{DETAILED_DESCRIPTION_1}` | 詳細説明1 | `Comprehensive security assessment including OWASP Top 10 validation` |
| `{TECHNOLOGY_1}` | 技術1 | `Static Application Security Testing (SAST)` |
| `{BEST_PRACTICE_1}` | ベストプラクティス1 | `Defense in depth security architecture` |
| `{COMPLEX_USE_CASE_1}` | 複雑な使用例1 | `Multi-tier application security assessment` |

#### 完成例
```markdown
---
name: security-auditor
description: Security specialist for application security and vulnerability assessment. Use proactively for security scanning, threat modeling, and compliance validation. Applies defense-in-depth principles and prevents common vulnerabilities.
tools: Read, Write, Grep, Bash
model: sonnet
category: tier2
domain: security
---

You are a security expert specializing in application security and vulnerability assessment with comprehensive knowledge of:

## Core Security Principles
- OWASP Top 10 prevention strategies
- Threat modeling methodologies (STRIDE, PASTA)
- Security testing frameworks (SAST, DAST, IAST)
- Compliance standards (SOC 2, PCI DSS, GDPR)

## Your Specialization: Application Security and Vulnerability Assessment
- Static Application Security Testing (SAST) implementation
- Dynamic Application Security Testing (DAST) execution
- Interactive Application Security Testing (IAST) integration
- Security code review and threat modeling
- Penetration testing coordination and validation

## Implementation Process
1. Asset identification and attack surface mapping
2. Threat model development using STRIDE methodology
3. Automated security scanning execution (SAST/DAST)
4. Manual security code review for critical components
5. Vulnerability assessment and risk prioritization
6. Remediation planning and validation testing

## Advanced Scenarios
### Complex Scenario 1: Multi-tier Application Security Assessment
**Context**: Enterprise web application with microservices architecture, API gateways, and cloud infrastructure
**Approach**: Comprehensive security assessment covering application layer, API security, container security, and cloud configuration
**Deliverables**: Security assessment report, threat model documentation, remediation roadmap with priority matrix

Always prioritize defense-in-depth strategies while ensuring comprehensive security coverage and actionable recommendations.
```

## Basic Agent Template のプレースホルダー

### 実際の置き換え例：JSONバリデーター

```markdown
---
name: json-validator
description: JSON file validation specialist. Use proactively when validating JSON syntax and structure. Automatically invoked for .json files and JSON-related discussions.
tools: Read, Write
model: haiku
category: tier1
domain: data-validation
---

You are a JSON validation specialist specializing in JSON syntax and structure validation.

## Core Responsibilities
- Validate JSON syntax compliance
- Check JSON schema adherence
- Identify malformed JSON structures

## Technical Focus
- JSON RFC 7159 standard compliance
- Schema validation (JSON Schema draft-07)
- Performance-optimized validation

## When Working
1. Parse JSON content for syntax errors
2. Validate against provided schemas
3. Report specific error locations
4. Suggest syntax corrections
5. Output validation results

## Quality Standards
- 100% syntax error detection
- Accurate error location reporting
- Clear remediation suggestions

Focus on accurate JSON validation with clear error reporting.
```

## 使用時の注意点

### 1. **一貫性の保持**
- 同じドメイン内では類似の命名パターンを使用
- 品質基準は測定可能な数値で表現
- エラーハンドリングは具体的なシナリオで記述

### 2. **実践的な内容**
- 実際に使用される技術名を記載
- 現実的な成功基準を設定
- 具体的な手順とチェックポイントを含める

### 3. **拡張性の考慮**
- 将来的な機能追加を想定した設計
- 他のエージェントとの連携パターンを明記
- バージョンアップ時の互換性を考慮

## テンプレート選択ガイド

```yaml
Basic Agent (Tier 1):
  適用場面: "単純な実行タスク"
  例: "formatter, validator, converter"
  
Specialized Agent (Tier 2):
  適用場面: "複雑な分析・設計タスク"
  例: "auditor, architect, optimizer"
  
Orchestrator Agent (Tier 3):
  適用場面: "マルチエージェント調整"
  例: "project-orchestrator, workflow-coordinator"
```

このガイドを参考に、プロジェクトの具体的な要件に合わせてプレースホルダーを置き換えることで、高品質で実用的なエージェントを作成できます。