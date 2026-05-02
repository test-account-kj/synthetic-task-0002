# Contributing to synthetic-task-0002

Thank you for your interest in contributing! This document walks you through everything you need to get the development environment up and running, as well as the conventions we follow when submitting changes.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Fork & Clone the Repository](#fork--clone-the-repository)
3. [Set Up the Development Environment](#set-up-the-development-environment)
4. [Running the Project Locally](#running-the-project-locally)
5. [Running Tests](#running-tests)
6. [Code Style & Linting](#code-style--linting)
7. [Submitting Changes](#submitting-changes)
8. [Reporting Issues](#reporting-issues)

---

## Prerequisites

Before you begin, make sure you have the following installed on your machine:

| Tool | Minimum Version | Notes |
|------|----------------|-------|
| [Git](https://git-scm.com/) | 2.30+ | Version control |
| [Node.js](https://nodejs.org/) / [Python](https://www.python.org/) | LTS / 3.9+ | Depending on your stack |
| A code editor | — | [VS Code](https://code.visualstudio.com/) is recommended |

> **Tip:** Use a version manager such as [nvm](https://github.com/nvm-sh/nvm) (Node.js) or [pyenv](https://github.com/pyenv/pyenv) (Python) to keep multiple runtime versions isolated.

---

## Fork & Clone the Repository

1. Click the **Fork** button at the top-right of the repository page to create your own copy.
2. Clone your fork locally:

   ```bash
   git clone https://github.com/<your-username>/synthetic-task-0002.git
   cd synthetic-task-0002
   ```

3. Add the upstream remote so you can pull in future changes:

   ```bash
   git remote add upstream https://github.com/test-account-kj/synthetic-task-0002.git
   git fetch upstream
   ```

---

## Set Up the Development Environment

### 1. Create an Isolated Environment

**Node.js projects** — dependencies are scoped to the project automatically via `node_modules`:

```bash
npm install        # or: yarn install / pnpm install
```

**Python projects** — use a virtual environment to avoid polluting your global Python installation:

```bash
python -m venv .venv
source .venv/bin/activate      # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Configure Environment Variables

Copy the example environment file and fill in any required values:

```bash
cp .env.example .env
```

Open `.env` in your editor and update the variables as needed. **Never commit secrets or personal credentials** — `.env` is already listed in `.gitignore`.

### 3. Install Pre-commit Hooks (Optional but Recommended)

Pre-commit hooks catch style and lint issues before they reach CI:

```bash
# Node.js
npx husky install

# Python
pip install pre-commit
pre-commit install
```

---

## Running the Project Locally

```bash
# Node.js
npm run dev

# Python
python main.py
```

The application will typically be available at `http://localhost:3000` (Node.js) or `http://localhost:8000` (Python/FastAPI/Django). Check the README for the exact port.

---

## Running Tests

Always run the test suite before opening a pull request:

```bash
# Node.js
npm test                # unit tests
npm run test:coverage   # with coverage report

# Python
pytest                        # unit tests
pytest --cov=. --cov-report=term-missing  # with coverage report
```

All tests must pass and coverage must not decrease.

---

## Code Style & Linting

We enforce consistent style through automated tooling so code reviews can focus on logic.

**Node.js / JavaScript / TypeScript:**

```bash
npm run lint        # run ESLint
npm run lint:fix    # auto-fix fixable issues
npm run format      # run Prettier
```

**Python:**

```bash
flake8 .           # linting
black .            # formatting
isort .            # import ordering
```

Please resolve all lint errors before submitting your pull request.

---

## Submitting Changes

1. **Create a feature branch** off of `main` (never commit directly to `main`):

   ```bash
   git checkout -b feat/your-feature-name
   ```

2. **Make your changes** in small, focused commits with clear messages following [Conventional Commits](https://www.conventionalcommits.org/):

   ```
   feat: add user authentication module
   fix: handle null pointer in payment service
   docs: update README with API examples
   ```

3. **Keep your branch up to date** with upstream:

   ```bash
   git fetch upstream
   git rebase upstream/main
   ```

4. **Push your branch** and open a Pull Request:

   ```bash
   git push origin feat/your-feature-name
   ```

5. Fill in the pull request template, link any related issues, and request a review.

### Pull Request Checklist

- [ ] All existing tests pass (`npm test` / `pytest`)
- [ ] New functionality is covered by tests
- [ ] Lint and formatting checks pass
- [ ] Documentation updated where necessary
- [ ] No secrets or sensitive data included

---

## Reporting Issues

If you encounter a bug or have a feature request:

1. Search [existing issues](https://github.com/test-account-kj/synthetic-task-0002/issues) to avoid duplicates.
2. If none exists, open a [new issue](https://github.com/test-account-kj/synthetic-task-0002/issues/new) and include:
   - A clear, descriptive title
   - Steps to reproduce the problem
   - Expected vs. actual behaviour
   - Your OS, runtime version, and any relevant logs

---

We appreciate every contribution, no matter how small. Happy coding! 🎉
