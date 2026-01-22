# Repository Template Generation Prompt

**Instructions for Jules (Agent):**
Please initialize a new repository with the following structure and file contents to create a "perfect" standardized template for the **CaDi-Team** organization.

---

### 1. CODEOWNERS
**File:** `CODEOWNERS`
**Description:** Defines code ownership.
**Content:**
```
# global owner
*       @CaDi-Team/developers

# .github owners
.github/ @CaDi-Team/platform-team
```

---

### 2. README.md
**File:** `README.md`
**Description:** Entry point documentation.
**Content:**
```markdown
# Project Name

[![CI Status](https://github.com/CaDi-Team/INSERT_REPO_NAME/actions/workflows/ci.yml/badge.svg)](https://github.com/CaDi-Team/INSERT_REPO_NAME/actions)
[![License: Proprietary](https://img.shields.io/badge/License-Proprietary-red.svg)](LICENSE)

## Description
[Insert a brief description of the project here.]

## Getting Started

### Prerequisites
*   [Tool 1]
*   [Tool 2]

### Installation
1.  Clone the repo
    ```sh
    git clone https://github.com/CaDi-Team/INSERT_REPO_NAME.git
    ```
2.  Install dependencies
    ```sh
    [insert install command]
    ```

## Usage
[Instruction on how to use the project]

## Roadmap
- [ ] Feature 1
- [ ] Feature 2

## Support
For support, email [support-email@cadi-team.com] or join our Slack channel.
```

---

### 3. CONTRIBUTING.md
**File:** `CONTRIBUTING.md`
**Description:** Contribution guidelines.
**Content:**
```markdown
# Contributing to CaDi-Team Projects

We love your input! We want to make contributing to this project as easy and transparent as possible, whether it's:

- Reporting a bug
- Discussing the current state of the code
- Submitting a fix
- Proposing new features

## GitHub Flow
We use [GitHub Flow](https://guides.github.com/introduction/flow/index.html), so all code changes happen through pull requests.

1.  Fork the repo and create your branch from `main`.
2.  If you've added code that should be tested, add tests.
3.  Ensure the test suite passes.
4.  Make sure your code lints.
5.  Issue that Pull Request!

## Commit Messages
We follow the [Conventional Commits](https://www.conventionalcommits.org/) specification.

*   `feat`: A new feature
*   `fix`: A bug fix
*   `docs`: Documentation only changes
*   `style`: Changes that do not affect the meaning of the code (white-space, formatting, etc)
*   `refactor`: A code change that neither fixes a bug nor adds a feature
*   `perf`: A code change that improves performance
*   `test`: Adding missing tests or correcting existing tests
*   `chore`: Changes to the build process or auxiliary tools and libraries such as documentation generation

## License
By contributing, you agree that your contributions are subject to the repository's proprietary license and remain the property of CaDi-Team.
```

---

### 4. SECURITY.md
**File:** `SECURITY.md`
**Description:** Security policy.
**Content:**
```markdown
# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.0.x   | :white_check_mark: |
| < 1.0   | :x:                |

## Reporting a Vulnerability

Use this section to tell people how to report a vulnerability.

Please report sensitive information via email to security@cadi-team.com. Do NOT create an issue for a vulnerability.
```

---

### 5. LICENSE
**File:** `LICENSE`
**Description:** Proprietary license.
**Content:**
```text
Copyright (c) 2024 CaDi-Team. All Rights Reserved.

NOTICE:  All information contained herein is, and remains the property of CaDi-Team and its suppliers, if any.  The intellectual and technical concepts contained herein are proprietary to CaDi-Team and its suppliers and may be covered by U.S. and Foreign Patents, patents in process, and are protected by trade secret or copyright law. Dissemination of this information or reproduction of this material is strictly forbidden unless prior written permission is obtained from CaDi-Team.
```

---

### 6. .gitignore
**File:** `.gitignore`
**Description:** Base ignore file.
**Content:**
```gitignore
# General
.DS_Store
*.log
node_modules/
build/
dist/
.env

# IDEs
.idea/
.vscode/
*.swp
```

---

### 7. .editorconfig
**File:** `.editorconfig`
**Description:** Coding style consistency.
**Content:**
```ini
root = true

[*]
end_of_line = lf
insert_final_newline = true
charset = utf-8
indent_style = space
indent_size = 2
trim_trailing_whitespace = true

[*.md]
trim_trailing_whitespace = false
```

---

### 8. Dependabot
**File:** `.github/dependabot.yml`
**Description:** Dependency updates.
**Content:**
```yaml
version: 2
updates:
  - package-ecosystem: "npm" # Update this based on the stack
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 10
    groups:
       dependencies:
          patterns:
            - "*"
```

---

### 9. Issue Templates
**File:** `.github/ISSUE_TEMPLATE/bug_report.md`
**Content:**
```markdown
---
name: Bug report
about: Create a report to help us improve
title: ''
labels: bug
assignees: ''
---

**Describe the bug**
A clear and concise description of what the bug is.

**To Reproduce**
Steps to reproduce the behavior:
1. Go to '...'
2. Click on '...'
3. Scroll down to '...'
4. See error

**Expected behavior**
A clear and concise description of what you expected to happen.

**Screenshots**
If applicable, add screenshots to help explain your problem.

**Desktop (please complete the following information):**
 - OS: [e.g. iOS]
 - Browser [e.g. chrome, safari]
 - Version [e.g. 22]
```

**File:** `.github/ISSUE_TEMPLATE/feature_request.md`
**Content:**
```markdown
---
name: Feature request
about: Suggest an idea for this project
title: ''
labels: enhancement
assignees: ''
---

**Is your feature request related to a problem? Please describe.**
A clear and concise description of what the problem is. Ex. I'm always frustrated when [...]

**Describe the solution you'd like**
A clear and concise description of what you want to happen.

**Describe alternatives you've considered**
A clear and concise description of any alternative solutions or features you've considered.

**Additional context**
Add any other context or screenshots about the feature request here.
```

---

### 10. Pull Request Template
**File:** `.github/PULL_REQUEST_TEMPLATE.md`
**Content:**
```markdown
## Description
Please include a summary of the change and which issue is fixed.

## Type of change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Checklist:
- [ ] My code follows the style guidelines of this project
- [ ] I have performed a self-review of my own code
- [ ] I have commented my code, particularly in hard-to-understand areas
- [ ] I have made corresponding changes to the documentation
- [ ] My changes generate no new warnings
- [ ] I have added tests that prove my fix is effective or that my feature works
- [ ] New and existing unit tests pass locally with my changes
```

---

### 11. Workflows (CI/CD)

**File:** `.github/workflows/ci.yml`
**Description:** Continuous Integration (Build, Test, Scan).
**Content:**
```yaml
name: CI

on:
  pull_request:
    branches: [ "main" ]
  push:
    branches: [ "main" ]

jobs:
  integration:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      # Composite Action: Build
      # Replace with actual path or repo reference
      - name: Build
        uses: CaDi-Team/shared-knowledge-ceneter/actions/build@main

      # Composite Action: Test
      - name: Test
        uses: CaDi-Team/shared-knowledge-ceneter/actions/test@main

      # Composite Action: Security Scan
      - name: Security Scan
        uses: CaDi-Team/shared-knowledge-ceneter/actions/security-scan@main
```

**File:** `.github/workflows/cd.yml`
**Description:** Continuous Delivery (Push, Deploy).
**Content:**
```yaml
name: CD

on:
  workflow_run:
    workflows: ["CI"]
    types:
      - completed
    branches:
      - main

jobs:
  delivery:
    if: ${{ github.event.workflow_run.conclusion == 'success' }}
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      # Ideally, you download artifacts from the CI run here if separated.
      # For now, we assume we might need to rebuild or this action handles it.

      # Composite Action: Push Artifact
      - name: Push Artifact
        uses: CaDi-Team/shared-knowledge-ceneter/actions/push@main

      # Composite Action: Deploy
      - name: Deploy
        uses: CaDi-Team/shared-knowledge-ceneter/actions/deploy@main
```
