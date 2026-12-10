
# Cypress Test Automation — JavaScript

## Project Overview

A web test automation project developed during the QA Automation course at Hillel IT School.

The project focuses on automated UI and functional testing, reusable test architecture, network interception, test reporting, and Continuous Integration.

The application under test is QAuto — a web application for managing cars and fuel expenses.

## Tech Stack

- Cypress
- JavaScript (ES6+)
- Node.js
- npm
- Mochawesome
- Docker
- Git & GitHub
- GitHub Actions

## Test Coverage

### Registration & Validation

- Positive and negative registration scenarios
- Form field validation
- Error message verification
- Successful user registration

### Header & Footer

- UI element verification
- Navigation testing
- Functional checks of header and footer components

### Garage & Expenses

- User authentication
- Adding a new car
- Car data verification
- Adding fuel expenses
- Expense data verification

### API & Network Interception

- Network request interception using `cy.intercept()`
- API response validation
- Synchronization of UI tests with API requests
- Car creation verification

## Test Automation Architecture

- Page Object Model (POM)
- Custom commands
- Reusable test logic
- Test assertions
- Separate test specifications
- Environment-specific configuration
- Network request interception

## Project Structure

```text
cypress-tests/
├── .github/
│   └── workflows/
├── cypress/
│   ├── e2e/
│   │   ├── api-intercept.cy.js
│   │   ├── garage-expenses.cy.js
│   │   ├── header-footer.cy.js
│   │   └── registration.cy.js
│   └── pages/
├── .gitignore
├── cypress.config.js
├── cypress.config.qauto.js
├── cypress.config.qauto2.js
├── package.json
├── package-lock.json
└── README.md
```

## Test Environments

The project supports two test environments with separate Cypress configuration files:

- QAuto: https://qauto.forstudy.space
- QAuto2: https://qauto2.forstudy.space

Environment-specific configurations allow tests to be executed against different application environments.

## Installation & Setup

Prerequisites:

- Node.js
- npm
- Git

Clone the repository:

```bash
git clone https://github.com/GavrishD/cypress-tests.git
cd cypress-tests
```

Install dependencies:

```bash
npm ci
```

## Running Tests

### Interactive Mode

Run Cypress for the QAuto environment:

```bash
npm run cy:qauto
```

Run Cypress for the QAuto2 environment:

```bash
npm run cy:qauto2
```

### Headless Mode

Run automated tests in Chrome:

```bash
npx cypress run --config-file cypress.config.qauto.js --browser chrome
```

## Test Reporting

Mochawesome is used to generate automated test execution reports.

Reporting includes:

- HTML and JSON reports
- Test execution results
- Passed and failed test information
- Test execution duration

Reports are generated in:

```text
cypress/reports/mochawesome/
```

## Docker & Continuous Integration

Automated test execution is configured using Docker and GitHub Actions.

The CI workflow includes:

- Dependency installation
- Automated test execution in Chrome Headless
- Test result reporting
- Uploading test artifacts and screenshots

## Test Execution Results

- Total tests: 22
- Test specifications: 4
- Execution environment: GitHub Actions
- Browser: Chrome Headless
- Reporting: Mochawesome

## Skills Demonstrated

- UI and functional test automation
- JavaScript programming
- Page Object Model (POM)
- Custom commands and reusable test logic
- Network interception
- API response validation
- Test environment configuration
- Automated test reporting
- Docker-based test execution
- Continuous Integration (CI)
- Git workflow

## Related Projects

- [QA Portfolio](https://github.com/GavrishD/QA-Portfolio)
- [Playwright Test Automation](https://github.com/GavrishD/playwright-tests)
- [JavaScript Fundamentals for QA Automation](https://github.com/GavrishD/aqa-advanced)
