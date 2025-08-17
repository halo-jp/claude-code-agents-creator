# Comprehensive Guide to Applying Domain-Driven Design (DDD) in Practice

This guide explains the mindset and guidelines for applying Domain-Driven Design (DDD) in practice through concrete steps.

It's important to understand DDD not merely as the application of technical patterns, but as a **thinking framework for tackling business complexity**.

## Overview of Applying DDD in Practice

DDD practice is divided into two major phases. The ideal flow is to first conduct **Strategic Design** to understand the entire business, then proceed with **Tactical Design** to implement individual domains in code.

### 1. Strategic Design: Aligning Business and Software Structure
- **Purpose:** Understand the core business problems that software should solve and focus development efforts. Divide the entire system into manageable units
- **Keywords:** Ubiquitous Language, Domain, Subdomain, Bounded Context

### 2. Tactical Design: Expressing Domain Models in Code
- **Purpose:** Precisely express models defined in strategic design through concrete code (classes and objects)
- **Keywords:** Entity, Value Object, Aggregate, Repository, Domain Service

Below, we'll explain the mindset and guidelines for each phase.

## [Step 1] Strategic Design: Understanding Business Core and Drawing Boundaries

This is most important in the early stages of software development. The analysis here determines the direction of the entire project.

### Approach 1: Cultivating a Common Language "Ubiquitous Language" with Experts

**Overview**
Developers and domain experts (those who know the business) use completely consistent common words (vocabulary, expressions) in conversations, documents, and even **code**.

**Guidelines**
- **Create a glossary:** Early in the project, collaborate with domain experts to list key terms and their definitions, sharing them with the entire team
- **Use consciously in conversations:** Always clarify word definitions during conversations, such as "Does this 'customer' refer to someone who has purchased a product at least once? Or does it include people who have only registered as members?"
- **Reflect in code:** Instead of ambiguous names like `User` or `Item`, use ubiquitous language directly in class and method names, such as `PurchasingCustomer` or `ProductForSale`

### Approach 2: Decomposing Business Domain into "Subdomains"

**Overview**
Divide the huge and complex entire business into smaller domains with separated concerns (subdomains) and classify each by importance.

**Guidelines**

#### Core Domain
- **Characteristics:** Source of business competitive advantage. The most complex part with high uniqueness
- **Action:** Invest the most talented people and apply DDD most rigorously. This is the highest priority area for in-house development
- **Examples:** "Recommendation engine" for e-commerce sites, "Credit assessment logic" for financial systems

#### Supporting Subdomain
- **Characteristics:** Supports the core domain but doesn't provide competitive advantage itself. Relatively complex business operations
- **Action:** Not as critical as core domain, but often developed in-house to fit business needs
- **Examples:** "Product catalog management" for e-commerce sites, CMS functionality

#### Generic Subdomain
- **Characteristics:** General functionality commonly needed across many businesses
- **Action:** Actively consider adopting packaged products or SaaS. There's low value in developing these in-house
- **Examples:** "Authentication functionality," "Payment gateway"

### Approach 3: Defining Model Scope "Bounded Context"

**Overview**
Clearly draw boundaries where ubiquitous language is valid - the scope where model consistency is maintained. Often corresponds one-to-one with subdomains.

**Guidelines**
- **Draw context maps:** Visualize how each context collaborates with others. This clarifies dependencies and responsibility boundaries between teams
  - **Example:** The word "product" has different meanings in "Product Context" and "Order Context." "Product" in "Product Context" has inventory quantities and costs, while "Product" in "Order Context" only needs information like order-time price and product name
- **Define relationships between contexts:** Pattern-ize collaboration methods between teams (e.g., Shared Kernel, Customer/Supplier, Anti-corruption Layer)

## [Step 2] Tactical Design: Expressing Domain Models in Code

Implement models defined in strategic design into code based on object-oriented principles.

### Approach 1: Distinguishing Things as "Entities" and "Value Objects"

#### Entity
- **Characteristics:** Objects that change state over time and are distinguished by unique identifiers (ID). Have lifecycles
- **Examples:** `Customer` (identified by customer ID), `Order` (identified by order ID)
- **Guidelines:** Consider whether ID distinction is necessary. Do you need to track "which" customer?

#### Value Object
- **Characteristics:** Collections of attributes defined only by their attribute values. Don't have identifiers and should preferably be immutable
- **Examples:** `Money` (currency and amount), `Address` (prefecture, city, municipality...)
- **Guidelines:** Consider whether objects with the same attributes can be considered identical. "100 yen" is "100 yen" regardless of who holds it

### Approach 2: Designing "Aggregates" as Units for Maintaining Consistency

**Overview**
Units that group multiple entities and value objects together to maintain data change consistency. Aggregates always have a single entity called the "aggregate root."

**Guidelines**
- **Align with transaction boundaries:** Design as units for maintaining business rules (invariants). An "Order" aggregate consists of order header and order details, maintaining rules like "orders cannot exist without order details"
- **Keep aggregates small:** Large aggregates cause performance degradation and contention
- **External access only through aggregate root:** Prohibit direct modification of objects within aggregates; always operate through aggregate root methods
- **Principle: Update only one aggregate per transaction:** Transactions spanning multiple aggregates might be a sign of complex design

### Approach 3: "Repository" for Separating Persistence and "Domain Service" for Logic Without a Home

#### Repository
- **Overview:** Encapsulates logic related to aggregate persistence (saving to and reading from DB). This allows domain models to be unaware of database existence
- **Guidelines:** Create per aggregate unit (e.g., `OrderRepository`). Provide methods like `save(order)` and `findById(orderId)`, behaving like collections

#### Domain Service
- **Overview:** Place for domain-specific important business logic that doesn't belong to specific entities or value objects
- **Guidelines:** Use for operations involving multiple aggregates (e.g., bank `transfer` processing operates on two aggregates: sender and receiver accounts) or complex calculation logic. Avoid overuse; first consider whether logic can be written in entities or value objects

## Mindset for Practice

- **Domain experts are your best partners:** DDD absolutely cannot succeed with developers alone. Prioritize dialogue with specialists who know the business intimately
- **Don't aim for perfection from the start:** Begin with the most important core domain and build small successes incrementally
- **Model while moving your hands:** Use whiteboards and sticky notes to draw diagrams while discussing as a team, refining models collaboratively
- **Make architecture your ally:** "Clean Architecture" and "Hexagonal Architecture," which separate domain layers from other concerns (UI, DB, etc.), work very well with DDD

## Summary

Domain-Driven Design has high learning costs, but its value continues to increase in modern software development where business complexity is growing. Please use these concepts as reference and tackle practical application in your work.

DDD is not just a technical methodology but a powerful approach for building software that truly serves business needs. Through strategic and tactical design, teams can create systems that remain maintainable and adaptable as business requirements evolve.