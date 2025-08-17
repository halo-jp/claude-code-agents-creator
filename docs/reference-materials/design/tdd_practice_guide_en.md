# Test-Driven Development (TDD) Practice Guide

Test-Driven Development (TDD) in web system development is not merely a testing technique, but a design methodology and development philosophy for efficiently creating high-quality, maintainable software. Understanding its essence is the key to successfully implementing TDD in practice.

## What is TDD?

TDD is a development methodology where you write test code that defines the specifications your code should meet before writing the production code (code that becomes product functionality).

Development proceeds by repeating the following three steps in short cycles. This cycle is known as "Red-Green-Refactor."

### Red

First, write a failing test for the functionality you're about to implement. Since the implementation doesn't exist yet, this test will necessarily fail (red).

The purpose of this step is to clearly define the specifications of the functionality to be implemented and establish the goal for the code you're about to write.

### Green

Write the minimal production code necessary to make the red test pass.

The goal here is not code elegance or efficiency, but simply making the test pass (turning it green). Even somewhat brute-force implementations are acceptable.

### Refactor

With the safety net of passing tests (green), improve the code's design.

Eliminate duplicate code, simplify complex logic, improve variable names, and enhance code readability and maintainability. Proceed while ensuring tests continue to pass before and after refactoring.

By rapidly cycling through these steps in small units, software grows steadily and healthily.

## Why is TDD Necessary? ~ The Essential Value TDD Brings ~

The benefits gained from practicing TDD go beyond simply reducing bugs. Rather, the conceptual advantages outlined below represent TDD's true value.

### 1. Quality Improvement and Specification Clarification

TDD prevents bug introduction at very early stages of the development cycle. More importantly, the act of writing test code itself becomes a process of deeply understanding and clarifying the specifications of the functionality being created.

**Living Documentation**
- Test code becomes "living documentation" that concretely shows what the code "should do" and "how it should behave"
- Prevents proceeding with implementation under ambiguous specifications and reduces misalignment between developers

**Early Bug Detection**
- Bugs can be immediately discovered by testing right after feature implementation
- Fixing costs are dramatically lower than finding bugs after time has passed

### 2. Automatic Design Improvement

TDD forces developers to write "testable code," which consequently leads to excellent software design principles.

**Toward Loose Coupling and High Cohesion**
- To test a particular functionality, if that functionality is strongly dependent on other parts, testing becomes difficult
- This naturally leads to designs that make individual classes or methods have smaller responsibilities (high cohesion) and reduce dependencies on other components (loose coupling)
- Design patterns like Dependency Injection (DI) tend to be adopted naturally

**Simple Implementation**
- Starting with "minimal code to make tests pass" makes it less likely to implement **excessive features based on speculation about future needs (YAGNI - You Ain't Gonna Need It)**
- As a result, the entire system becomes simpler and easier to understand

### 3. "Confidence in Change" as a Safety Net

Web systems aren't finished once built; they assume continuous feature additions and changes. The comprehensive test suite created through TDD dramatically lowers the psychological barriers to such "changes."

**Confident Refactoring**
- As long as existing tests continue to pass, you can confidently make bold changes to code's internal structure, knowing the system's behavior remains intact
- This state of "being able to refactor anytime" maintains code health long-term

**Preventing Regression**
- Immediately detect "regression" where existing functionality unintentionally breaks due to new feature additions or bug fixes
- This allows developers to confidently modify the codebase

## TDD's Relationship with Other Development and Testing Methods

### TDD vs Traditional Testing (Test-After)

Traditional development has a testing phase waiting after all implementation is complete. This has completely different purposes and effects from TDD.

**Difference in Purpose**
- **TDD:** Development methodology for producing well-designed code. Testing is part of the process
- **Test-After:** Verification activity to guarantee the quality of completed code

**Feedback Cycle Length**
- TDD provides feedback in minutes, while test-after can take days to weeks, resulting in larger setbacks when problems are discovered

### TDD and BDD (Behavior-Driven Development)

BDD is a concept derived from TDD, further developing TDD.

**Difference in Perspective**
- **TDD:** Tests "behavior" of units like classes and methods from a developer's perspective
- **BDD:** Incorporates perspectives from business analysts and customers, describing system "behavior" in forms closer to natural language (Given-When-Then, etc.)

**Expanded Purpose**
- BDD emphasizes not only code quality but also facilitating team communication and bridging gaps between business requirements and implementation

## Mindset for Practical Implementation

**TDD is Not a Silver Bullet**
- Introducing TDD doesn't immediately make development easier
- Mastery takes time, and initial costs occur from writing test code
- However, these costs are always recovered through reduced future maintenance and bug-fixing costs

**Where to Start**
- You don't need to write all code with TDD
- Start with core business logic or complex, bug-prone areas for effectiveness
- Difficult-to-test areas like UI or external API integration can be postponed

**Establishing as Culture**
- TDD is both an individual skill and team development culture
- Share knowledge and experience across the team through pair programming and understand its value for success

TDD can be seen as an extremely rational investment that sacrifices immediate development speed slightly to leave future development teams with the significant assets of "confidence in change" and a "healthy codebase."

## Technologies Used in TDD (Tools & Frameworks)

While TDD isn't dependent on specific technologies, utilizing the following tool sets significantly smooths the development process. Various options exist for different languages and environments.

### 1. Unit Testing Frameworks

These are the core tools of TDD, providing basic functionality for writing test code, execution, and result verification (assertions).

**Main Roles**
- Test structuring, test execution, success/failure reporting

**Representative Examples**
- **Java:** JUnit, TestNG
- **JavaScript/TypeScript:** Jest, Mocha, Vitest (particularly popular in frontend and Node.js development)
- **Python:** pytest, unittest (standard library)
- **Ruby:** RSpec, Minitest
- **PHP:** PHPUnit
- **Go:** Standard testing package

### 2. Test Double (Mock/Stub) Libraries

Used when test target code depends on external systems like databases or external APIs, to isolate tests and run them stably. These fake objects are collectively called test doubles.

**Main Roles**
- Isolate external dependencies and verify only the behavior of the test target

**Types of Test Doubles**
- **Stub:** A fake that returns predetermined values for specific calls during testing
- **Mock:** A more sophisticated fake that can verify whether expected methods were called as expected

**Representative Examples**
- **Java:** Mockito, EasyMock
- **Python:** unittest.mock (standard library), pytest-mock
- **JavaScript/TypeScript:** Built-in mock functionality in Jest, Sinon.JS
- **Ruby:** RSpec Mocks

### 3. Assertion Libraries

Libraries for asserting that test results are "as expected." While many unit testing frameworks include these, independent libraries exist that allow more expressive descriptions.

**Main Roles**
- Compare code execution results with expected values and fail tests if they don't match

**Representative Examples**
- **Java:** AssertJ, Hamcrest (JUnit also includes basic assertions)
- **JavaScript/TypeScript:** Chai (often used with Mocha)

### 4. Coverage Measurement Tools

Tools that measure and visualize what percentage of production code was executed by tests (test coverage).

**Main Roles**
- Identify areas lacking tests and help improve test comprehensiveness

**Important Note**
- 100% coverage is not the goal. Coverage is just one quality indicator

**Representative Examples**
- **Java:** JaCoCo
- **Python:** Coverage.py
- **JavaScript/TypeScript:** Istanbul (nyc)

### 5. CI/CD (Continuous Integration/Continuous Delivery) Tools

Environment that automatically runs all tests whenever code is pushed to the repository. Essential for maintaining TDD's "safety net" role across the entire team.

**Main Roles**
- Immediately detect regression (unintended functionality degradation) when code changes

**Representative Examples**
- GitHub Actions, Jenkins, CircleCI, GitLab CI/CD

## Documentation Required for TDD

One of TDD's important philosophies is that "test code itself is the most accurate documentation." Therefore, documentation volume tends to be less compared to traditional development methods.

### 1. Test Code Itself (Most Important)

This is the "living documentation" in TDD.

**Roles**
- Accurately describes how each system component should behave in executable form
- By writing clear method names and test case descriptions, other developers can easily understand code specifications

**Conditions for Good Test Code**
- Clear naming that shows what's being tested (e.g., `test_account_locks_after_three_failed_login_attempts`)
- Each test case verifies only one thing
- Simple enough for anyone to understand

### 2. Requirements Specification / User Stories

Documents that serve as input for starting TDD.

**Roles**
- Define "what should be developed" and "what conditions the system should meet"
- Become the **source material for writing "failing tests (red)"** in TDD's first step

**Format**
- In agile development, user stories and acceptance criteria correspond to this
- Example: For the user story "As a user, I want to reset my password," acceptance criteria like "When entering a valid email address, a reset link is sent" and "When entering an invalid email address, an error message is displayed" become the basis for test cases

### 3. Design Documentation (Minimal as Needed)

While TDD promotes simple design bottom-up, documentation for overviewing overall system structure can be effective.

**Roles**
- Share high-level design concepts like overall system architecture, complex component interactions, and database schemas that can't be fully expressed through individual test code

**Format**
- C4 model, UML component diagrams or sequence diagrams, ER diagrams, etc.

**Mindset**
- Overly detailed design documents can't keep up with code changes and quickly become obsolete
- In TDD, it's better to keep these to a minimum and delegate details to test code as "living documentation"

### 4. Team Testing Conventions

Rules for maintaining consistency when practicing TDD as a team.

**Roles**
- Maintain consistent test code quality and ensure readable code regardless of who writes it

**Example Content**
- Test case naming conventions
- How to use test doubles (mock/stub)
- How to write assertions
- Guidelines for test granularity

## Summary

The key to TDD success isn't blindly introducing these tools and documents, but understanding "why they're necessary" and selecting what fits your team's situation.

TDD isn't mastered overnight, but through continuous practice, it's a powerful methodology for building better software development culture. Understanding its value as a team and introducing it gradually is the shortcut to success.