# Web System Design Best Practices and Anti-Patterns

Web system design significantly impacts all subsequent development, operations, and maintenance activities. This comprehensive guide covers best practices and anti-patterns to avoid in modern web system design, considering scalability, maintainability, security, and performance.

## 1. Architecture Design

How you define the overall system structure is one of the most critical decisions.

### ✅ Best Practices

#### Loose Coupling, High Cohesion
- Design each component (service, module) to operate, change, and deploy independently (loose coupling)
- Group related functionality within a single component (high cohesion)

#### Appropriate Architecture Style Selection
**Microservices**
- Suitable for large, complex systems
- Increases team autonomy and technology selection freedom, but comes with distributed system complexity

**Modular Monolith**
- Optimal for small to medium projects or initial stages
- Maintains simplicity with a single deployment unit while clearly defining module boundaries, making future microservice migration easier

#### API-First Design
- Define API specifications (interfaces) first
- Enables parallel development of frontend and backend, facilitating smooth team communication

#### Asynchronous Processing
- Handle time-consuming processes (email sending, video encoding, batch processing) asynchronously via message queues (e.g., RabbitMQ, AWS SQS)
- Maintains user responsiveness while processing heavy operations in the background

#### Stateless Applications
- Design application servers to hold no state (session information, etc.)
- Externalize state to databases or cache servers (like Redis) to enable easy horizontal scaling (scale-out)

### ❌ Anti-Patterns

#### Big Ball of Mud
- State where component boundaries are unclear and everything is tightly coupled
- Changes become difficult, and any modification causes unexpected side effects

#### Distributed Monolith
- Microservices that are tightly coupled (heavy use of synchronous calls, strong dependencies on shared databases)
- Results in requiring simultaneous deployment of all services, losing microservice benefits while retaining distributed system complexity

#### God Object / God Module
- State where all functionality and responsibility is concentrated in one class or module
- Violates single responsibility principle, making testing and modification extremely difficult

#### Premature Optimization
- Introducing excessive performance tuning or complex architectures before clear bottlenecks are identified
- No need to aim for "web scale" from the beginning. Be mindful of YAGNI (You Ain't Gonna Need It) principle

#### Reinventing the Wheel
- Creating custom message queues or O/R mappers when proven libraries or managed services exist
- Unless there's a special reason, leverage existing solutions

## 2. Application Design

Code-level design principles that directly impact maintainability and testability.

### ✅ Best Practices

#### SOLID Principles Adherence
- Fundamental principles of object-oriented design
- Makes code clean, understandable, and extensible

#### Clean Architecture / Hexagonal Architecture
- Separate business logic (domain) from technical details like frameworks, UI, and databases
- Makes business logic testing easier and resilient to technical changes

#### Dependency Injection (DI) Utilization
- Achieve loose coupling by injecting dependencies from external sources
- Major benefit of making mocks easier to use in unit testing

#### Proper Logging and Error Handling
**Structured Logging**
- Output logs in JSON format for easier searching and aggregation

**Appropriate Log Levels**
- Use INFO, WARN, ERROR levels appropriately

**Error Handling**
- Don't suppress errors; properly propagate them to upper layers or log and halt processing
- Return user-friendly error messages to users

#### Externalized Configuration
- Separate database connection information and API keys from code, managing them through environment variables or configuration files (The Twelve-Factor App principle)

### ❌ Anti-Patterns

#### Fat Controller / Fat Model
- State in MVC frameworks where business logic is excessively concentrated in controllers or models
- Logic should be extracted to service classes or domain objects

#### Magic Numbers / Magic Strings
- Meaningless numbers or strings written directly in code
- Should be defined as named constants

#### Hard-coding
- Embedding values that might change (URLs, file paths, configuration values) into code
- Separate into configuration files or environment variables

#### Ignoring Errors
- Catching exceptions in try-catch blocks but doing nothing (empty catch)
- Makes problem discovery significantly difficult

#### Excessive Comments
- Comments explaining "what is being done" indicate poor code
- Make code self-documenting with clear variable and method names
- Use comments to explain "why this was done" - design intent

## 3. Data Layer Design

Design concerning data persistence and access methods. Significantly affects performance and consistency.

### ✅ Best Practices

#### Appropriate Database Selection (Polyglot Persistence)
- Use different databases according to purpose:
  - Relational (PostgreSQL, MySQL)
  - NoSQL (MongoDB, DynamoDB)
  - Search engines (Elasticsearch)
  - Cache (Redis), etc.

#### Database Normalization
- In relational databases, eliminate data redundancy and maintain consistency
- Usually, up to third normal form is sufficient

#### Proper Index Utilization (Indexing)
- Add indexes to columns frequently used in WHERE clauses and JOINs to improve search speed
- However, be careful not to over-index as it degrades write performance

#### Connection Pooling
- Pool and reuse connections to avoid database connection/disconnection overhead

#### Caching Strategy
- Cache frequently accessed but infrequently updated data (e.g., Redis, Memcached) to significantly reduce database load and improve response speed

### ❌ Anti-Patterns

#### N+1 Problem
- In O/R mappers, after retrieving N records with one query, issuing N additional queries to get related information for each record
- Address with Eager Loading (bulk loading)

#### Storing Large BLOBs in DB
- Directly storing large binary data like images and videos in databases
- Bloats databases and degrades performance
- Store files in object storage (like AWS S3) and save paths or URLs in DB

#### Missing or Excessive Indexes
- No indexes cause full scans and delays
- Too many indexes degrade write (INSERT/UPDATE/DELETE) performance

#### Lack of Backup and Recovery Plans
- No system exists where "data loss is acceptable"
- Regular backups and testing actual restore capability are essential

## 4. Infrastructure & Operations

The foundation infrastructure and its operation methods. Directly affects reliability and scalability.

### ✅ Best Practices

#### Infrastructure as Code (IaC)
- Manage infrastructure configuration as code using tools like Terraform or CloudFormation
- Enables infrastructure reproducibility, version control, and reviews

#### CI/CD (Continuous Integration/Continuous Delivery)
- Build pipelines that automatically test code changes and deploy to production automatically (or with one click)
- Improves deployment frequency and safety

#### Monitoring & Alerting
- Monitor key metrics measuring system health (latency, traffic, error rate, saturation)
- Tune alerts to notify only when "action is required" to prevent alert fatigue

#### Containerization
- Package applications with their environments using container technologies like Docker
- Eliminates "it worked in development but not in production" problems and simplifies deployment

#### Redundancy and Failover
- Eliminate single points of failure (SPOF) by configuring servers, databases in multiple instances (redundancy) with automatic failover mechanisms during failures

### ❌ Anti-Patterns

#### Manual Deployment
- Deployment through manual file copying or command execution
- Error-prone, time-consuming, and non-reproducible

#### Snowflake Server
- Unique servers with repeated manual configuration changes that can never be reproduced with the same configuration
- Difficult to recover during failures. Prevented by IaC

#### Single Point of Failure (SPOF)
- Components whose failure stops the entire system
- Need design eliminating SPOF in all areas: load balancers, databases, DNS, etc.

#### Operations Without Monitoring
- State where problems are only noticed after they occur
- Learning about failures from user reports is the worst pattern. Proactive monitoring is essential

## 5. Security

"Shift-left" - incorporating security from the design stage is crucial.

### ✅ Best Practices

#### Defense in Depth
- Establish multiple defense layers (WAF, firewall, input validation, access control, etc.) so that if one security measure is breached, the next can prevent attacks

#### Principle of Least Privilege
- Grant users and system components only the minimum privileges necessary to perform their roles

#### Input Validation and Output Escaping
**Input Validation**
- Always validate all inputs on the server side and reject malicious data (SQL injection, XSS prevention)

**Output Escaping**
- Always escape data that could be interpreted as HTML or JavaScript when outputting to screens (XSS prevention)

#### Dependency Vulnerability Management
- Regularly scan vulnerabilities in libraries and frameworks being used (Dependabot, Snyk, etc.) and update promptly

#### HTTPS Enforcement
- Encrypt all communications with HTTPS to prevent eavesdropping and tampering

### ❌ Anti-Patterns

#### Plain Text Password Storage
- Absolutely prohibited practice
- Use strong hashing algorithms with salt like Bcrypt or Argon2

#### Security through Obscurity
- Believing safety comes from keeping algorithms or specifications secret
- Design with the assumption that vulnerabilities will eventually be discovered

#### Custom Encryption Algorithms
- Unless you're an expert, never implement proprietary encryption methods
- Use proven, standard libraries

#### Outputting Sensitive Information to Logs or Error Messages
- Outputting session IDs, passwords, API keys to logs or error screens leads to information leakage

## Summary

These best practices and anti-patterns are not absolute rules but guidelines that should be selected and applied according to project context: scale, team skills, budget, deadlines, etc.

What's important is clarifying the intent behind design choices and forming team consensus. With the premise that systems constantly change, maintaining an attitude of continuous improvement and learning is key to building excellent web systems.