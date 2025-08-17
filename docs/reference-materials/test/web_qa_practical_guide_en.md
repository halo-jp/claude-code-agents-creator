# Practical Principles Guide for Web System QA

This comprehensive guide explains effective principles for Web System Quality Assurance (QA) that are valuable in practical work.

Web system Quality Assurance (QA) is not merely "bug hunting." It is **an important activity for delivering valuable experiences to users and contributing to business success**. Here we systematically present effective principles for achieving this purpose, from basic concepts to specific practical methods.

## I. Basic QA Mindset: Cultivating Quality Culture

Effective QA begins by establishing it as a culture for everyone involved in development, not just the work of a specific team.

### 1. Quality is Everyone's Responsibility (Whole Team Approach)

QA engineers are not the only ones responsible for quality. It's most important that **everyone on the team - developers, product managers, designers, etc. - has the mindset of being "quality stakeholders."** Developers ensure quality through unit testing and code reviews, QA engineers guarantee overall system quality from a third-party perspective, and each role contributes to quality improvement.

### 2. Early Involvement (Shift Left) ⬅️

Rather than conducting quality assurance activities in the latter half (right side) of the development process, the mainstream approach is "Shift Left" - **getting involved from early stages (left side) like requirements definition and design**. If specification ambiguities and potential risks can be discovered early, rework costs can be dramatically reduced.

**Specific Actions**
- Participate in reviews of requirements definition and specification development, asking questions and pointing out contradictions from a user perspective
- Share testing perspectives during the design stage and promote testable design (Testability)

### 3. User-Centered Perspective (User First)

Always keep in mind **"Who are the users of this system?" and "What do users want to achieve with this feature?"** when conducting tests. It's important to verify not just whether it works according to specifications, but whether it's truly usable and valuable for users.

## II. Practical Test Strategy and Planning

Strategic, planned approaches based on strategy achieve both quality and efficiency, rather than ad hoc testing.

### 1. Risk-Based Approach ⚖️

Comprehensively testing all functions is impossible in terms of time and cost. Therefore, evaluate risks such as **"Where are defects likely to be hidden?" and "Where would the impact be greatest if defects occur?"** and determine test priorities.

**Risk Evaluation Perspectives**
- **Impact:** Business impact, scope of user impact
- **Probability:** Code complexity, new development areas, past defect occurrence locations
- **Priority:** (High) Impact "Large" × Probability "Large" → (Low) Impact "Small" × Probability "Small"

### 2. Test Planning 🗺️

Clarify who will test what, by when, in which environment, and how. Even for non-large-scale projects, basic planning is essential for aligning team understanding.

**Items to Include in Plans**
- **Test Scope:** Target functions for this test and excluded functions
- **Test Types:** Functional testing, regression testing, performance testing, etc.
- **Assignees and Schedule:** Responsible parties and timeframes for each test
- **Test Environment:** Servers, devices, browsers, account information to use
- **Completion Criteria:** Such as "no critical defects in major functions"

## III. Effective Test Design and Execution

Designing high-quality test cases and executing them systematically and flexibly prevents overlooking defects.

### 1. Utilizing Test Design Techniques 🛠️

Rather than relying solely on experience and intuition, systematic test design techniques can efficiently improve coverage.

- **Equivalence Partitioning:** A technique that divides valid and invalid data into groups (equivalence classes) and tests representative values from each group
- **Boundary Value Analysis:** A technique that intensively tests values at specification boundaries (e.g., if input allows up to 100 characters, test 99, 100, 101 characters) and their surroundings. Very effective since defects often occur at boundaries
- **Decision Tables:** A technique that organizes complex specifications where results change based on combinations of multiple conditions in table format to create test cases

### 2. Combining "Scripted Testing" and "Exploratory Testing"

It's important to leverage the strengths of both and combine them in a balanced way.

#### Scripted Testing
- Testing that follows procedures of pre-created test cases
- **Strengths:** Ensuring coverage, executable by anyone, suitable for regression test automation
- **Weaknesses:** Easy to miss defects not in procedures, prone to becoming formalistic

#### Exploratory Testing
- Testing that explores defects by operating the system based on tester experience and skills, without deciding test cases in detail beforehand
- **Strengths:** Easy to discover defects not in specifications or caused by unexpected user operations
- **Weaknesses:** Dependent on tester skills, difficult to ensure coverage

### 3. Strategic Introduction of Test Automation 🤖

The key to success is strategically determining **"what to automate and what not to automate."**

#### Tests Suitable for Automation
- **Regression Testing:** Testing to confirm that existing functions aren't adversely affected by feature additions or modifications. Most effective for automation since the same content is repeated each time
- **API Testing:** Can run stably and quickly with minimal impact from UI changes
- **Routine Checks:** Such as form validation checks

#### Tests Not Suitable for Automation (Manual Preferred)
- **Usability Testing:** Evaluation of design and usability
- **Exploratory Testing:** Testing requiring human creativity and exploration
- **One-time Tests:** Cost of creating automation scripts doesn't justify the effort

## IV. Communication and Feedback

Smooth communication directly leads to rapid problem resolution and improved team performance.

### 1. Clear and Reproducible Defect Reporting

Poor defect reports steal developer investigation time and cause delays in fixes. Aim for reports where **"anyone can understand the situation and reproduce the steps."**

**Information to Include (5W1H)**
- **What:** Brief overview of the defect
- **Where:** URL, screen name, function name where it occurred
- **When:** Date and time of occurrence, version, timing of operation
- **Who (Environment):** OS, browser type and version, account permissions
- **How:** **Reproduction steps** described specifically and accurately
- **Expected Result vs Actual Result:** Clearly describe what should happen versus what actually happened
- **Supplementary Information:** Screenshots, videos, error logs, etc.

### 2. Collaborative Relationship with Developers 🤝

QA and developers are not adversaries. They are **partners aiming for the same goal (creating good products)**. When pointing out defects, avoid expressions that attack individuals and aim for constructive communication based on objective facts.

- **Good Example:** "When following these steps, XX error occurred. Please confirm."
- **Bad Example:** "Why are such simple bugs still remaining?"

## Basic QA Principles

### Quality Definition and Goal Setting
- **User-Perspective Quality Definition:** Clarify functionality, usability, and performance that users expect
- **Measurable Quality Indicators:** Set specific numerical targets like response time, error rate, availability
- **Alignment with Business Requirements:** Confirm alignment between business goals and quality goals

### Preventive Quality Assurance
- **Shift Left Approach:** Implement quality activities from early stages of the development process
- **Participation in Design Reviews:** QA team involvement from architecture design stage
- **Requirements Clarification:** Early identification and clarification of ambiguous requirements

## Test Strategy Development

### Test Pyramid Practice

```
         E2E Tests (10%)
      Integration Tests (20%)
   Unit Tests (70%)
```

- **Unit Test Focus:** Build foundation of fast, stable tests
- **Appropriate Integration Test Placement:** Efficiently verify component interactions
- **E2E Test Minimization:** Limit to important user scenarios

### Risk-Based Testing
- **Risk Assessment Matrix:** Determine test priorities by Impact × Probability
- **Critical Path Identification:** Focus testing on business-critical functions
- **Test Coverage Optimization:** Set coverage targets according to risk

## Test Automation Principles

### Automation Strategy
- **ROI-Considered Automation:** Automate from high cost-effectiveness test cases
- **Ensuring Maintainability:** Apply patterns like Page Object Model, data-driven testing
- **Continuous Improvement:** Regularly evaluate test execution time, reliability, maintainability

### Automation Framework Selection
- **Alignment with Technical Stack:** Consider development team skill sets
- **Cross-Browser Support:** Utilize Selenium Grid, BrowserStack, etc.
- **CI/CD Integration:** Integrate with Jenkins, GitLab CI, GitHub Actions, etc.

## Performance Testing Practice

### Types of Performance Testing
- **Load Testing:** Verify operation under normally expected load
- **Stress Testing:** Understand system limits
- **Spike Testing:** Verify responsiveness to sudden load increases
- **Endurance Testing:** Confirm stability during long-term operation

### Performance Indicators
- **Response Time:** Page load time, API response time
- **Throughput:** Processing capacity per unit time
- **Resource Utilization:** CPU, memory, network bandwidth usage
- **Error Rate:** Error occurrence rate during load increases

## Security Testing Integration

### Security Testing Perspectives
- **Authentication/Authorization:** Verify appropriate access control
- **Input Validation:** Confirm SQL injection, XSS countermeasures
- **Data Protection:** Encryption, appropriate handling of personal information
- **Session Management:** Secure session processing implementation

### Security Testing Tools
- **Static Analysis Tools:** SonarQube, Checkmarx, etc.
- **Dynamic Analysis Tools:** OWASP ZAP, Burp Suite, etc.
- **Dependency Checking:** npm audit, OWASP Dependency Check

## Mobile Support and Cross-Browser Testing

### Responsive Design Testing
- **Breakpoint Verification:** Display confirmation at each screen size
- **Touch Operation Verification:** Confirm swipe, pinch zoom, etc.
- **Device-Specific Functions:** Test camera, GPS, push notifications, etc.

### Browser Compatibility
- **Target Browser Clarification:** Define support targets and versions
- **Progressive Enhancement:** Guarantee basic function operation
- **Polyfill Utilization:** Ensure backward compatibility for new features

## Accessibility Testing

### WCAG Compliance Verification
- **Perceivable:** Alternative text, color contrast ratios
- **Operable:** Keyboard operation, sufficient operation time
- **Understandable:** Clear navigation, error messages
- **Robust:** Compatibility with assistive technologies

### Accessibility Testing Tools
- **Automated Checking Tools:** axe DevTools, WAVE
- **Screen Reader Testing:** NVDA, JAWS, VoiceOver
- **Keyboard Navigation:** Tab order, focus management

## QA in CI/CD

### Continuous Testing Implementation
- **Commit-Time Testing:** Unit tests, static analysis
- **Build-Time Testing:** Integration tests, API tests
- **Pre-Deployment Testing:** E2E tests, smoke tests
- **Production Environment Monitoring:** Synthetic Monitoring, Real User Monitoring

### Quality Gate Settings
- **Coverage Standards:** Code coverage, requirements coverage
- **Performance Standards:** Response time thresholds
- **Security Standards:** Vulnerability scan results
- **Test Success Rate:** Eliminate unstable tests

## Defect Management and Metrics

### Defect Management Process
- **Defect Classification:** Classification by severity, priority, category
- **Lifecycle Management:** Tracking from discovery to fix and verification
- **Root Cause Analysis:** Investigate causes for prevention of recurrence
- **Knowledge Sharing:** Team learning and improvement

### Quality Metrics
- **Defect Density:** Number of defects per lines of code
- **Defect Removal Efficiency:** Defect discovery rate in test phases
- **Mean Time to Fix:** Time from defect discovery to fix
- **Regression Defect Rate:** Re-occurrence rate after fixes

## Team Collaboration and Communication

### Collaboration with Development Teams
- **Agile QA:** Test execution within sprints
- **Pair Testing:** Collaboration between developers and QA engineers
- **Participation in Test-Driven Development:** Support test case creation
- **Continuous Feedback:** Daily standups, retrospectives

### Stakeholder Communication
- **Quality Reports:** Dashboards, regular reports
- **Risk Visualization:** Early sharing of quality risks
- **Improvement Proposals:** Propose and implement process improvements
- **User Feedback Utilization:** Collect quality information from production environment

## Adapting to New Technologies

### AI-Powered Testing
- **Test Case Generation:** Create test scenarios using machine learning
- **Anomaly Detection:** Early problem discovery through log analysis
- **Visual Testing:** UI change detection using image recognition
- **Predictive Analysis:** Predict and prevent defect occurrence

### Container and Microservices Testing
- **Inter-Service Testing:** API contract testing, service virtualization
- **Chaos Engineering:** Fault tolerance verification through failure injection
- **Distributed Tracing:** Track processing across microservices
- **Container Security:** Image scanning, runtime protection

## Practical Checklist

### Project Start
- [ ] Define quality goals and KPIs
- [ ] Create test strategy and test plan
- [ ] Define test environment requirements
- [ ] Select tools and frameworks

### Development Phase
- [ ] Participate in requirements reviews
- [ ] Create and update test cases
- [ ] Implement automated tests
- [ ] Execute continuous testing

### Pre-Release
- [ ] Execute regression testing
- [ ] Run performance tests
- [ ] Conduct security scans
- [ ] Review release notes

### Post-Release
- [ ] Monitor production environment
- [ ] Collect user feedback
- [ ] Respond to incidents
- [ ] Conduct retrospectives

## Summary

By being conscious of these principles and incorporating them into daily work, web system quality will steadily improve and greatly contribute to user and business success.

Effective web system QA is not merely test execution, but a comprehensive approach for building in quality. Early involvement, automation utilization, continuous improvement, and sharing quality awareness across the entire team are keys to success.

By practicing these principles, you can achieve high-quality web system development and operation, improving user satisfaction and maximizing business value.