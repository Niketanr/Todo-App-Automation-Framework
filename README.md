# Todo App Automation Framework

> A scalable end-to-end web automation testing framework developed using **Playwright** and **TypeScript** to automate and validate the core functionalities of the TodoMVC web application.

---

## Project Overview

This project automates the core functionalities of the TodoMVC web application using **Playwright** and **TypeScript**. It is designed to demonstrate modern end-to-end web automation testing practices with fast, reliable, and maintainable test scripts.

The framework validates user interactions such as task creation, completion, filtering, and deletion using Playwright's powerful testing capabilities and built-in assertions.

---

## Objectives

- Automate end-to-end user workflows
- Reduce manual testing effort
- Validate application functionality using automated tests
- Build a maintainable and scalable automation framework
- Generate detailed HTML execution reports

---

## Tech Stack

| Technology | Purpose |
|------------|---------|
| TypeScript | Programming Language |
| Playwright | Browser Automation |
| Playwright Test | Test Runner |
| Node.js | Runtime Environment |
| HTML Reporter | Test Reporting |
| Git | Version Control |
| GitHub | Source Code Repository |

---

## Framework Architecture

```
Playwright Test Runner
          │
          ▼
      Test Scripts
          │
          ▼
 Playwright Browser API
          │
          ▼
     TodoMVC Web Application
```

---

## Automated Test Scenarios

### Task Management

- Create a new task
- Add multiple tasks
- Mark task as completed
- Mark all tasks as completed
- Delete completed tasks

### Task Filtering

- View Active tasks
- View Completed tasks
- View All tasks

### Validation

- Verify task creation
- Verify completed task status
- Verify task filtering
- Verify task deletion

### Reporting

- Generate Playwright HTML Report
- View execution summary

---

## Project Structure

```
Todo-App-Automation-Framework
│
├── tests
│   └── todo.spec.ts
│
├── playwright-report
├── test-results
├── package.json
├── package-lock.json
├── playwright.config.ts
├── README.md
└── .gitignore
```

---

## Prerequisites

Before running this project, ensure you have:

- Node.js (v18 or later)
- Visual Studio Code
- Playwright
- Git

---

## Installation

Clone the repository

```bash
git clone https://github.com/Niketanr/Todo-App-Automation-Framework.git
```

Navigate to the project

```bash
cd Todo-App-Automation-Framework
```

Install dependencies

```bash
npm install
```

Install Playwright browsers

```bash
npx playwright install
```

---

## Running the Tests

Run all tests

```bash
npx playwright test
```

Run tests in headed mode

```bash
npx playwright test --headed
```

Run a specific test

```bash
npx playwright test tests/todo.spec.ts
```

---

## Test Reports

Generate and open the HTML report

```bash
npx playwright show-report
```

The report includes:

- Test Execution Summary
- Pass / Fail Status
- Execution Duration
- Error Details
- Screenshots (if configured)
- Trace Information (if enabled)

---

## Framework Highlights

- End-to-End Automation
- Playwright with TypeScript
- Built-in Assertions
- Fast Test Execution
- Cross-Browser Support
- HTML Test Reports
- Clean & Maintainable Test Structure
- Easy to Extend

---

## Future Enhancements

- Page Object Model (POM)
- Data-Driven Testing
- Parallel Test Execution
- Cross-Browser Testing
- GitHub Actions CI/CD
- Jenkins Integration
- Screenshot on Failure
- Video Recording
- Trace Viewer
- Retry Failed Tests
- Environment Configuration
- API Testing Integration

---

## Learning Outcomes

Through this project, I gained practical experience in:

- Playwright Automation
- TypeScript
- End-to-End Testing
- Functional Testing
- Automated Assertions
- HTML Reporting
- Browser Automation
- Git & GitHub

---

## Author

**R. Niketan**

Computer and Communication Engineering Student

- GitHub: https://github.com/Niketanr
- LinkedIn: https://www.linkedin.com/in/your-linkedin-profile
- Email: niketanniketan71@gmail.com

---

## License

This project is developed for educational and portfolio purposes.

<img width="1915" height="857" alt="image" src="https://github.com/user-attachments/assets/af84d0d1-17c7-48c7-829b-78183cbcdcaf" />
<img width="940" height="503" alt="image" src="https://github.com/user-attachments/assets/01b4345a-8e7d-42a2-9497-6091f90a467c" />


