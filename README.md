# Software Testing PEP 2027

## 📌 Overview
This repository contains my Software Testing practice and automation scripts developed as part of the PEP 2027 program. It includes automated test cases using Playwright for web application testing.

The objective of this repository is to learn and practice:
- Web Automation Testing
- End-to-End (E2E) Testing
- UI Testing
- Test Execution using Playwright
- Test Reporting

---

## 🚀 Tech Stack

- JavaScript
- Node.js
- Playwright

---

## 📂 Project Structure

```
Software_Testing_PEP_2027/
│
├── .github/
│   └── workflows/
│       └── GitHub Actions workflows
│
├── tests/
│   └── Test scripts
│
├── login-script.js
│   └── Login automation script
│
├── playwright.config.js
│   └── Playwright configuration
│
├── package.json
│
├── package-lock.json
│
├── auto.bat
│
└── .gitignore
```

---

## ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/KomalJoshi17/Software_Testing_PEP_2027.git
```

Move to the project directory

```bash
cd Software_Testing_PEP_2027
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

## ▶️ Running Tests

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
npx playwright test tests/<test-file>.spec.js
```

---

## 📊 View Test Report

After execution, generate and open the HTML report

```bash
npx playwright show-report
```

---

## ✨ Features

- Automated browser testing
- Login automation
- Cross-browser support
- Headless and headed execution
- HTML reports
- Easy project configuration

---

## 📖 Learning Outcomes

This project helped me understand:

- Playwright fundamentals
- Writing automated test scripts
- Test execution and reporting
- Browser automation
- Assertions and validations
- Test organization
- Git and GitHub workflow

---

## 🔮 Future Improvements

- Data-driven testing
- Page Object Model (POM)
- API testing
- CI/CD integration using GitHub Actions
- Parallel execution
- Screenshot and video capture on failures

---

## 👩‍💻 Author

**Komal Joshi**

B.Tech Computer Science Engineering  
Lovely Professional University

GitHub: https://github.com/KomalJoshi17

---

## ⭐ If you found this repository useful, consider giving it a star.
