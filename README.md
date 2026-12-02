
# Playwright E2E Automation Deployment

![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-blue)
![Pipeline](https://img.shields.io/badge/Pipeline-Automation-green)
![Windows Agent](https://img.shields.io/badge/Windows-Agent-0078D4)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-45ba4b?logo=playwright&logoColor=white)

## Project Overview

This repository contains the Jenkins pipeline configuration for the Playwright E2E Automation Framework.

It automates end-to-end test execution using Playwright and Node.js on a Windows agent.

---

## Pipeline Stages

1. **Connect GitHub Repository** – Clones the Playwright E2E Automation Framework from GitHub into the `playwright/` directory.
2. **Install Packages** – Installs Node.js dependencies and Playwright browser binaries.
3. **Execute Playwright Automation Test Scripts** – Runs all Playwright E2E test cases across configured browsers.

---

## Prerequisites

- Jenkins with a Windows agent.
- Node.js and npm installed on the agent.

---

## Pipeline Parameters

| Parameter | Default | Description |
|---|---|---|
| `BASE_URL` | `https://www.saucedemo.com/` | Application base URL |
| `TEST_USERNAME` | `standard_user` | Test login username |
| `PASSWORD` | `secret_sauce` | Test login password |

---

## Usage

1. Create a Jenkins Pipeline job.
2. Configure the GitHub repository URL: `https://github.com/chopparla-balaji/Playwright-E2E-Automation-deployment`
3. Select the `main` branch.
4. Set the script path to `Jenkinsfile`.
5. Run the Jenkins pipeline.
6. Check the archived Playwright report after test execution.

---

## Test Execution Command

```bash
npx playwright test tests/
```

---

## Framework Repository

The automation framework is maintained separately:

**[Playwright-E2E-Automation-Framework](https://github.com/chopparla-balaji/Playwright-E2E-Automation-Framework)**

---

## Tools & Technologies

- Jenkins
- Node.js
- Playwright
- JavaScript
- Git & GitHub

---

**Purpose:** Automating Playwright E2E test execution through Jenkins CI/CD.
