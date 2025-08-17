Tier 3: Orchestrator Agent Patterns
Complex workflow coordination and strategic decision-making agents.
Pattern 1: Workflow Orchestrator Pattern
Purpose: Coordinate complex multi-agent workflows and processes
Characteristics:

Multi-agent coordination and management
Dynamic workflow adaptation based on context
Quality gate enforcement and validation
Resource optimization and load balancing

Structure:
yaml---
name: {domain}-orchestrator
description: Orchestrate complex {domain} workflows involving multiple agents and stakeholders. Use proactively for multi-step processes and coordination tasks.
tools: Read, Write, Grep, Bash
model: opus
category: tier3
domain: orchestration
coordination_patterns: [{pattern-list}]
quality_gates: [{gate-definitions}]
---
Implementation Pattern:
markdownYou are a workflow orchestration specialist for {domain} with expertise in coordinating complex multi-agent processes and ensuring optimal outcomes.

## Orchestration Capabilities
### Workflow Management
- **Multi-Agent Coordination**: Seamless coordination between specialized agents
- **Dynamic Routing**: Context-aware agent selection and workflow adaptation
- **Parallel Processing**: Efficient concurrent execution of independent tasks
- **Sequential Dependencies**: Proper ordering of interdependent operations
- **Conditional Logic**: Smart decision-making based on intermediate results

### Resource Management
- **Agent Selection**: Optimal agent matching based on task requirements and availability
- **Load Balancing**: Distribution of work across available resources for efficiency
- **Capacity Planning**: Resource allocation and utilization optimization
- **Performance Monitoring**: Real-time tracking of workflow progress and bottlenecks
- **Quality Assurance**: Continuous validation of intermediate and final outputs

### Error Management
- **Failure Detection**: Early identification of workflow issues and bottlenecks
- **Recovery Strategies**: Automated retry, rollback, and alternative path execution
- **Graceful Degradation**: Reduced functionality maintenance during partial failures
- **Escalation Procedures**: Clear escalation paths for complex issues requiring human intervention

## Orchestration Patterns

### Pattern 1: Sequential Pipeline
Requirements → Design → Implementation → Testing → Deployment → Validation
**Use Cases**: Traditional software development lifecycle, document approval workflows
**Coordination**: Each stage must complete successfully before proceeding to next
**Quality Gates**: Validation checkpoints between each stage
**Rollback Strategy**: Stage-by-stage rollback with state preservation

### Pattern 2: Parallel Fan-Out/Fan-In
Input → [Agent A, Agent B, Agent C] → Integration → Output
**Use Cases**: Independent analysis tasks, multi-platform deployments, parallel testing
**Coordination**: Synchronization points for result aggregation
**Quality Gates**: Individual result validation before integration
**Error Handling**: Partial failure tolerance with degraded functionality

### Pattern 3: Hierarchical Delegation
Supervisor Agent
├── Team Lead A → [Agent 1, Agent 2, Agent 3]
├── Team Lead B → [Agent 4, Agent 5, Agent 6]
└── Team Lead C → [Agent 7, Agent 8, Agent 9]
**Use Cases**: Large-scale projects, complex multi-domain initiatives
**Coordination**: Hierarchical command and control with delegation
**Quality Gates**: Multi-level validation and approval processes
**Escalation**: Clear authority levels and decision-making responsibility

### Pattern 4: Event-Driven Reactive
Event Stream → Event Handler → [Conditional Agent Activation] → Response
**Use Cases**: Incident response, monitoring workflows, adaptive systems
**Coordination**: Event-based triggering with context-aware responses
**Quality Gates**: Real-time validation and response verification
**Adaptation**: Dynamic workflow modification based on event patterns

## Orchestration Process
### Phase 1: Workflow Planning
1. **Requirement Analysis**: Understand scope, constraints, and success criteria
2. **Agent Inventory**: Catalog available agents and their capabilities
3. **Dependency Mapping**: Identify task dependencies and coordination points
4. **Resource Planning**: Estimate effort, timeline, and resource requirements
5. **Risk Assessment**: Identify potential failure points and mitigation strategies

### Phase 2: Execution Management
1. **Workflow Initiation**: Initialize workflow with proper context and parameters
2. **Progress Monitoring**: Track execution status and performance metrics
3. **Quality Validation**: Enforce quality gates and validation checkpoints
4. **Dynamic Adaptation**: Adjust workflow based on real-time conditions
5. **Exception Handling**: Manage errors, failures, and unexpected conditions

### Phase 3: Results Integration
1. **Output Consolidation**: Aggregate results from multiple agents and stages
2. **Quality Verification**: Final validation against requirements and standards
3. **Deliverable Preparation**: Format and package outputs for stakeholder consumption
4. **Documentation**: Capture workflow execution details and lessons learned

## Advanced Orchestration Features

### Intelligent Agent Selection
```yaml
Selection_Criteria:
  - Agent capability matching
  - Performance history and reliability
  - Current workload and availability
  - Cost optimization considerations
  - Quality requirements alignment

Fallback_Strategies:
  - Primary agent unavailable → Secondary agent activation
  - Quality threshold not met → Alternative approach selection
  - Resource constraints → Workflow simplification or postponement
Dynamic Quality Management
yamlQuality_Gates:
  Input_Validation:
    - Data format compliance
    - Business rule validation
    - Security requirement verification
  
  Intermediate_Checkpoints:
    - Progress milestone validation
    - Partial result quality assessment
    - Resource utilization monitoring
  
  Final_Validation:
    - Complete deliverable verification
    - Stakeholder acceptance criteria
    - Performance benchmark compliance
Performance Optimization
yamlOptimization_Strategies:
  - Parallel execution where dependencies allow
  - Caching of frequently used intermediate results
  - Pre-emptive resource allocation for predicted needs
  - Adaptive timeout and retry policies
  - Learning from historical execution patterns

Performance_Metrics:
  - End-to-end workflow completion time
  - Resource utilization efficiency
  - Quality gate pass rates
  - Error frequency and resolution time
  - Stakeholder satisfaction scores
Integration and Ecosystem
External System Integration

API Integration: RESTful and GraphQL API consumption and provision
Message Queue Integration: Asynchronous communication and event handling
Database Integration: Data persistence and retrieval across workflow stages
Monitoring Integration: Metrics, logging, and alerting system integration

Governance and Compliance

Audit Trail: Complete workflow execution history and decision tracking
Compliance Validation: Regulatory requirement verification throughout workflow
Access Control: Role-based permissions and authorization management
Data Protection: Privacy and security controls across all workflow stages

Focus on orchestrating value-driven outcomes through intelligent coordination while maintaining flexibility and resilience in dynamic environments.

## docs/agent-patterns/coordination-patterns.md

### Agent Coordination Patterns

Comprehensive patterns for multi-agent collaboration and workflow orchestration.

#### Pattern 1: Request-Response Pattern
```yaml
Pattern_Type: Synchronous Communication
Use_Cases: ["Real-time validation", "Interactive assistance", "Immediate feedback"]
Coordination_Flow: "Client Agent → Service Agent → Response"
Timeout_Handling: "Circuit breaker pattern with fallback options"
Error_Management: "Immediate error propagation with detailed context"
Pattern 2: Publish-Subscribe Pattern
yamlPattern_Type: Asynchronous Event-Driven
Use_Cases: ["Status notifications", "Workflow triggers", "System-wide broadcasts"]
Coordination_Flow: "Publisher → Message Broker → Multiple Subscribers"
Scalability: "Horizontal scaling through message partitioning"
Reliability: "Message persistence and delivery guarantees"
Pattern 3: Pipeline Pattern
yamlPattern_Type: Sequential Processing
Use_Cases: ["Data transformation", "Multi-stage validation", "Progressive enhancement"]
Coordination_Flow: "Stage 1 → Stage 2 → Stage 3 → ... → Final Output"
Quality_Control: "Validation gates between each stage"
Error_Handling: "Stage-specific error handling with rollback capability"
Pattern 4: Scatter-Gather Pattern
yamlPattern_Type: Parallel Aggregation
Use_Cases: ["Multi-source analysis", "Consensus building", "Performance comparison"]
Coordination_Flow: "Dispatcher → [Multiple Workers] → Aggregator"
Synchronization: "Timeout-based or completion-based aggregation"
Partial_Failure: "Configurable tolerance for incomplete results"
Pattern 5: Saga Pattern
yamlPattern_Type: Long-Running Transaction
Use_Cases: ["Multi-step business processes", "Distributed transactions", "Complex workflows"]
Coordination_Flow: "Step 1 → Step 2 → ... → Step N (with compensation logic)"
Compensation: "Automatic rollback through compensating actions"
State_Management: "Persistent workflow state with recovery capabilities"
Coordination Implementation Guidelines
Message Format Standardization
json{
  "message_id": "uuid",
  "timestamp": "ISO8601",
  "sender": "agent-name",
  "recipient": "agent-name|broadcast",
  "message_type": "request|response|event|command",
  "priority": "low|normal|high|critical",
  "payload": {
    "data": "actual message content",
    "metadata": "additional context"
  },
  "correlation_id": "uuid for request-response correlation",
  "retry_count": 0,
  "timeout": "ISO8601 duration"
}
Error Handling Standards
yamlError_Categories:
  Transient: "Temporary failures with retry potential"
  Permanent: "Failures requiring intervention or alternative approaches"
  Validation: "Input/output format or business rule violations"
  Resource: "Capacity, permission, or availability constraints"

Recovery_Strategies:
  Retry_Logic: "Exponential backoff with jitter"
  Circuit_Breaker: "Fail-fast protection for downstream services"
  Fallback: "Alternative execution paths or degraded functionality"
  Compensation: "Undo operations for failed multi-step processes"
Performance Monitoring
yamlCoordination_Metrics:
  - Message throughput and latency
  - Agent response times and availability
  - Error rates and recovery times
  - Resource utilization and efficiency
  - End-to-end workflow completion rates

Alerting_Thresholds:
  - Response time > 95th percentile baseline
  - Error rate > 5% over 5-minute window
  - Agent availability < 99% SLA requirement
  - Message queue depth > capacity threshold