# Nexesis Documentation

Official documentation for the Nexesis project.

## Purpose

This repository maintains the product, engineering, architecture, API, integration, security, testing, deployment, and operational documentation for Nexesis.

Intended audience: developers, QA engineers, DevOps engineers, technical leads, product stakeholders, and future maintainers.

## Technology

| Area      | Tool                  |
| --------- | --------------------- |
| Format    | Markdown              |
| Framework | Zensical              |
| Theme     | Classic (dark/light)  |
| Config    | `zensical.toml`       |

## Prerequisites

- Python 3.12 or later
- pip

## Quick start (local dev)

### 1. Create a virtual environment and install dependencies

```bash
python -m venv .venv
source .venv/bin/activate
pip install zensical
```

On Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install zensical
```

### 2. Serve locally

```bash
zensical serve
```

Open the local URL shown in the terminal.

### 3. Build

```bash
zensical build --clean --strict
```

Output is placed in the `site/` directory.

---

## Run with Docker

```bash
docker build -t nexesis-docs .
docker run -d -p 3001:3001 --name nexesis-docs nexesis-docs
```

Open [http://localhost:3001](http://localhost:3001).

---

## Documentation principles

1. Documentation must reflect verified application behavior.
2. Technical statements must be traceable to source code, configuration, tests, or approved specifications.
3. Security-sensitive values must never be committed.
4. API contracts must document authentication, validation, responses, and error behavior.
5. Planned functionality must be clearly distinguished from implemented functionality.
6. Documentation changes must be reviewed alongside the relevant application changes.

## Contribution workflow

1. Create a feature branch.
2. Update the relevant Markdown files under `docs/`.
3. Validate navigation, links, examples, and technical accuracy.
4. Run `zensical build --clean --strict`.
5. Open a pull request for review.
6. Merge only after required checks pass.

## Documentation status

Each page must be validated against the current Nexesis implementation before it is considered authoritative.
