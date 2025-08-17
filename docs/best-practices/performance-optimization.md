Agent Performance Optimization
1. Model Selection Optimization
Complexity-Based Selection
yaml# Simple tasks (formatting, validation)
model: haiku
expected_complexity: low
token_efficiency: high

# Analysis tasks (review, audit)
model: sonnet
expected_complexity: medium
balanced_performance: optimal

# Orchestration tasks (coordination, strategy)
model: opus
expected_complexity: high
quality_priority: maximum
2. Tool Usage Optimization
Efficient Tool Patterns
yaml# ❌ Inefficient: Reading large files entirely
tools: Read

# ✅ Efficient: Targeted searches
tools: Read, Grep, Glob
Caching Strategies

Cache frequently accessed reference data
Minimize repeated file reads
Use efficient search patterns (Grep before Read)
Implement result memoization for expensive operations

3. Coordination Efficiency
Optimal Handoff Patterns
markdown# ✅ Efficient handoff
Agent A: Processes data and outputs structured result
Agent B: Receives structured input, minimal processing needed

# ❌ Inefficient handoff
Agent A: Outputs raw data
Agent B: Reprocesses everything from scratch
4. Resource Management
Memory Management

Process large datasets in chunks
Clean up temporary data promptly
Avoid holding large objects in memory
Use streaming for large file operations

Concurrency Considerations

Design for parallel execution where possible
Avoid shared state between concurrent agents
Implement proper synchronization for shared resources
Monitor resource contention and bottlenecks

5. Performance Monitoring
Key Metrics to Track

Average response time per agent
Token consumption patterns
Tool usage efficiency
Error rates and retry patterns
Resource utilization metrics

Optimization Triggers

Response time exceeds baseline by 50%
Token usage increases without proportional quality gain
Error rates exceed 5% for routine operations
Resource contention detected in multi-agent workflows

Continuous Improvement Process

Establish baseline performance metrics
Monitor performance continuously
Identify bottlenecks and optimization opportunities
Implement targeted improvements
Measure impact and adjust strategies
Document optimization patterns for reuse