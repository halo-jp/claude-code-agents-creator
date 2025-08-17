# Basic Principles Guide

## 1. Design Philosophy

### Security First
In all design and implementation decisions, prioritize security as the foremost consideration. When there is a trade-off between convenience of feature implementation and security, security should be prioritized as a general principle.

### Defense in Depth
Do not rely on a single countermeasure; implement designs with multiple defense layers including access control, input validation, WAF, encryption, and other protective measures.

### Pursuit of Simplicity (Keep it Simple)
Complex designs increase the attack surface. Strive for modular designs that are as simple, understandable, and testable as possible.

## 2. Quality Characteristics

### Readability
Adhere to consistent naming conventions and coding styles that can be easily understood by other AI agents and humans.

### Maintainability
Thoroughly implement Separation of Concerns (SoC) and maintain loose dependencies to enable easy feature additions and specification changes.

### Scalability
Adopt architectures that consider scalability to handle future load increases and feature expansions.

## 3. Architecture

- Clearly define the responsibilities of each layer and the data flow between layers
- Strictly maintain the direction of dependencies, ensuring that upper layers do not depend on lower layers

## 4. Application of Design Principles

### SOLID Principles
The five fundamental principles of object-oriented design. Aim for code that is resilient to change and highly reusable.

### KISS (Keep It Simple, Stupid)
Strive for simple designs and eliminate unnecessary complexity.

### YAGNI (You Ain't Gonna Need It)
The principle of not implementing features that are not currently needed.

### DRY (Don't Repeat Yourself)
Avoid code duplication and promote commonality.

## 5. Coding Standards

### Naming Conventions
Establish naming rules for variables, constants, functions, classes, file names, etc. (e.g., camelCase, PascalCase, snake_case). The goal is to make the role understandable just by looking at the name.

### Formatting
- Indentation style (spaces or tabs, quantity)
- Maximum characters per line
- Line break positions should be unified
- Automation with formatter tools like Prettier is effective

### Comments
**Writing Guidelines**
- Describe "why you are doing this (Why)" rather than "what you are doing (What)"
- Explain the background of complex logic or implementations whose intent is not immediately clear
- Establish annotation rules for TODO, FIXME, etc.

### Prohibited Practices
Establish rules against practices that tend to cause bugs, such as prohibiting the use of magic numbers and avoiding abuse of global variables.

## 6. Hybrid Approach Design & Implementation

### Combined Snapshot and Historical Data Design
- Snapshot data for efficient retrieval of current state
- Historical data for tracking change history
- Adoption of hybrid approaches combining both

### Granular Entity Design
- Divide entities into appropriate granularities
- Design with clear separation of responsibilities
- Structure considering maintainability and extensibility

### Data Consistency Strategy Development
- Clear definition of transaction boundaries
- Appropriate placement of consistency constraints
- Consideration of eventual consistency in distributed systems

### Functional Responsibility Separation
Ensure maintainability and extensibility by clearly separating responsibilities between functions and tables.

- Clearly define the responsibilities of each table
- Appropriate mapping between functions and data structures
- Ensure flexibility for future changes