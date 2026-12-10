
# Cypress Test Automation — JavaScript

## Project Overview

A web test automation project developed during the QA Automation course at Hillel IT School.

The application under test is QAuto — a web application for managing cars and fuel expenses.

The project focuses on UI and functional test automation, reusable test architecture, network interception, test reporting, and Continuous Integration (CI).

## Tech Stack

- Cypress (16.1.1)
- JavaScript (ES6+)
- Node.js
- npm
- Mochawesome (8.1.1)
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
- Car creation
- Car data verification
- Fuel expense creation
- Expense data verification

### API & Network Interception

- Network request interception using `cy.intercept()`
- API response validation
- Synchronization of UI tests with API requests
- Car creation verification

## Test Automation Architecture

- Page Object Model (POM)
- Custom commands and reusable test logic
- Test fixtures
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
│   ├── fixtures/
│   ├── pages/
│   ├── reports/
│   │   └── mochawesome/
│   └── support/
├── .gitignore
├── cypress.config.js
├── cypress.config.qauto.js
├── cypress.config.qauto2.js
├── package.json
├── package-lock.json
└── README.md
```

### Directory Description

| Directory | Description |
|---|---|
| `.github/workflows/` | GitHub Actions CI configuration |
| `cypress/e2e/` | Automated end-to-end test specifications |
| `cypress/fixtures/` | Test fixture data |
| `cypress/pages/` | Page Object Model classes |
| `cypress/reports/mochawesome/` | Automated test reports |
| `cypress/support/` | Custom commands and shared configuration |

## Test Environments

The project supports two test environments with separate Cypress configuration files:

- QAuto
- QAuto2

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

Mochawesome is used to generate automated test execution reports, including test results and execution details.

Reports are available in:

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

[View GitHub Actions workflow runs](https://github.com/GavrishD/cypress-tests/actions)

## Test Execution Results

- Total automated tests: 22
- Test specifications: 4
- Browser: Chrome Headless
- CI platform: GitHub Actions
- Reporting: Mochawesome

## Related Projects

- [QA Portfolio](https://github.com/GavrishD/QA-Portfolio)
- [Playwright Test Automation](https://github.com/GavrishD/playwright-tests)
- [JavaScript Fundamentals for QA Automation](https://github.com/GavrishD/aqa-advanced)
