# 🔐 DevSecOps Secure CI/CD Pipeline

**Automated security gates for a containerized Flask application, with isolated negative tests that demonstrate how vulnerable code and images are rejected.**

![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?logo=githubactions&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?logo=docker&logoColor=white) ![Python](https://img.shields.io/badge/Python-Flask-3776AB?logo=python&logoColor=white) ![Security](https://img.shields.io/badge/Security-Gates-16a34a) ![Trivy](https://img.shields.io/badge/Trivy-Image%20Scan-0ea5e9)

**A hands-on DevSecOps lab using GitHub Actions, Docker, Gitleaks, Semgrep, and Trivy. Syft SBOM generation and OWASP ZAP DAST are planned extensions.**

## 🧭 Overview

Security checks should be repeatable and visible before an application is deployed. This project builds a small Flask service into a Docker image and adds automated checks for source-code issues, exposed secrets, and known container vulnerabilities.

It also includes **intentionally insecure test fixtures** to demonstrate that security gates can reject unsafe inputs. These fixtures are separate from the Flask application and must never be deployed.

> **Status:** This README describes the lab configuration and expected outcomes. A green or red workflow is evidence only after its logs have been inspected. Do not interpret a failed setup step as a successful vulnerability detection.

## 🏗️ Architecture

```mermaid
flowchart TB
    D["👩‍💻 Developer push / manual trigger"] --> G["⚙️ GitHub Actions"]
    G --> S["🔑 Gitleaks: secret scanning"]
    G --> A["🔎 Semgrep: Python SAST"]
    S --> T["🧪 Pytest + Docker build"]
    A --> T
    T --> V["🛡️ Trivy: Flask image scan"]
    V -->|No blocking findings| OK["✅ Security gate passes"]
    V -->|HIGH / CRITICAL findings| NO["⛔ Security gate fails"]
    G --> N["⚔️ Isolated negative tests"]
    N --> E["Semgrep: eval() example"]
    N --> L["Trivy: Log4j 2.14.1 image"]
    E --> F["🔴 Expected rejection"]
    L --> F
    style OK fill:#10b981,stroke:#047857,color:#fff
    style NO fill:#ef4444,stroke:#b91c1c,color:#fff
    style F fill:#ef4444,stroke:#b91c1c,color:#fff
    style G fill:#0ea5e9,stroke:#0369a1,color:#fff
```

## 📁 Repository layout

```text
devsecops-secure-cicd/
├── 🐍 app.py                         # Flask service: / and /health
├── 🐳 Dockerfile                     # Non-root Flask container
├── 📦 requirements.txt               # Flask and Gunicorn dependencies
├── 🚫 .dockerignore                  # Excludes local development files
├── 🔒 .gitleaks.toml                 # Custom synthetic-secret rules
├── 🔎 .semgrep/
│   └── python-security.yml          # Detects eval() usage
├── 🧪 tests/
│   └── test_app.py                  # Flask endpoint tests
├── ⚔️ security-tests/
│   ├── fake_credentials.py          # Synthetic secrets only
│   ├── vulnerable_example.py        # Intentionally unsafe eval()
│   └── Dockerfile.trivy-vulnerable  # Log4j 2.14.1 detection fixture
├── 🔄 .github/workflows/
│   ├── ci.yml                       # Main CI, Gitleaks and Semgrep
│   ├── semgrep-test.yml             # Negative SAST test
│   ├── trivy-scan.yml               # Flask container scan
│   └── trivy-vulnerable-test.yml    # Negative container scan
└── 📝 README.md
```

*Layout reflects the files developed in this lab. Confirm the files exist on the repository's default branch before publishing this README.*

## 🚀 Quick start (Windows)

**Prerequisites:** Windows, PowerShell, Python 3, Git, Docker Desktop and VS Code. GitHub Actions runs on hosted Linux runners, so Kali Linux is not required.

```powershell
git clone https://github.com/Anis2tak/devsecops-secure-cicd.git
cd devsecops-secure-cicd
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip install pytest
.\.venv\Scripts\python.exe -m pytest -v
```

Build and run the Flask container:

```powershell
docker build -t devsecops-flask:local .
docker run --rm --name devsecops-app -p 5000:5000 devsecops-flask:local
```

In another terminal:

```powershell
Invoke-RestMethod http://localhost:5000/
Invoke-RestMethod http://localhost:5000/health
```

**Expected:** `/` returns a JSON status of `running`; `/health` returns `healthy`. Stop the container with `Ctrl+C`.

## 🔍 How the security controls work

| 🔐 Control | ⚙️ Implementation | 🛡️ Security effect |
|---|---|---|
| Unit tests | Pytest | Checks Flask endpoints before build |
| Non-root container | Dockerfile `USER appuser` | Limits application process privileges |
| Secret scanning | Gitleaks + custom TOML rule | Flags recognizable secrets and synthetic markers |
| SAST | Semgrep rule for `eval(...)` | Rejects this unsafe code pattern |
| Container scanning | Trivy, OS + library packages | Reports known CVEs in image dependencies |
| Security gates | Non-zero exit code + GitHub Actions dependencies | Stops dependent jobs when a check fails |
| SBOM | Syft | **Planned:** inventory software components |
| DAST | OWASP ZAP | **Planned:** dynamic Web security testing |

## ⚔️ Controlled security tests

These tests use **only synthetic credentials and intentionally vulnerable lab fixtures**. Do not add real passwords, tokens, private keys or production images.

### 🔑 Scenario 1: Gitleaks synthetic credentials

`security-tests/fake_credentials.py` contains fake password, token, API-key, database and hash markers. `.gitleaks.toml` adds a rule matching the `DEMO_...` test strings.

**Expected:** a scan that includes these fixtures reports findings. Because the main Gitleaks job checks Git history, retaining the fixture in `main` may keep that job red. A clean mainline requires a separate test scope or an explicit, narrowly documented test exclusion; do not disable genuine secret detection.

### 🔎 Scenario 2: Semgrep negative test

`security-tests/vulnerable_example.py` intentionally contains `eval(user_input)`.

```powershell
semgrep scan --error --config .semgrep/python-security.yml security-tests/vulnerable_example.py
```

**Expected:** `python-dangerous-eval` is reported and the command exits non-zero. The dedicated **Semgrep Security Gate Test** workflow demonstrates this rejection. The main Semgrep scan targets `app.py`, not the test fixture.

### 🐳 Scenario 3: Trivy scans the Flask image

Run **Trivy Flask Security Scan** in the repository's GitHub **Actions** tab. The workflow builds `devsecops-flask:scan` and checks OS and library vulnerabilities.

**Expected:** the job passes only when no findings match the configured HIGH/CRITICAL gate. A clean result is not guaranteed; the outcome depends on the actual image and vulnerability database.

### ⚠️ Scenario 4: Trivy rejects a vulnerable image

Run **Trivy Vulnerable Image Test** separately. Its Dockerfile adds **Log4j Core 2.14.1**, which is affected by **CVE-2021-44228**.

**Expected:** Trivy reports a blocking vulnerability and the job fails. Confirm that the log identifies a CVE; a Docker build failure or scanner installation error does **not** validate the gate. Never deploy this test image.

## 🔄 GitHub Actions workflows

| Workflow | Purpose | Expected behavior |
|---|---|---|
| `ci.yml` | Gitleaks → Semgrep → tests and Docker build | Passes only if required checks pass |
| `semgrep-test.yml` | Analyze intentionally unsafe Python | 🔴 Deliberate failure when rule matches |
| `trivy-scan.yml` | Scan the Flask image | ✅/🔴 Depends on actual findings |
| `trivy-vulnerable-test.yml` | Scan the Log4j test image | 🔴 Expected vulnerability gate failure |

To run a workflow: **Actions → select workflow → Run workflow → main**. For negative tests, inspect the exact failed step and finding, not just the red status.

## 📊 Verification checklist

| Test | Expected | Evidence to capture |
|---|---|---|
| Flask `/health` | HTTP 200 + `healthy` | PowerShell response |
| Pytest | Both endpoint tests pass | CI test log |
| Docker non-root | UID 10001 | `docker exec <container> id` |
| Gitleaks fixture | Synthetic markers detected | Gitleaks finding ID |
| Semgrep fixture | `python-dangerous-eval` detected | Semgrep log and failed gate |
| Flask Trivy scan | Actual CVE results | Scan output and job status |
| Log4j Trivy test | CVE finding and failed gate | Vulnerability ID and failed step |
| Syft SBOM | Not yet implemented | Future artifact |
| OWASP ZAP DAST | Not yet implemented | Future report |

**These are expected checks, not a claim that every test has passed.** Save the workflow run URL, commit SHA, date, tool version and relevant log excerpts when recording results.

## 📝 Evidence and reporting

For a professional DevSecOps portfolio, document for each run:

- Workflow name, date and commit SHA.
- Tool and scanner version.
- Input tested (Flask image or isolated vulnerable fixture).
- Findings (rule ID, CVE and severity where applicable).
- Expected vs. observed outcome.
- Whether the failure came from a security gate or a technical error.

## ⚠️ Scope and limitations

- Educational DevSecOps laboratory, **not** a production deployment pipeline.
- Synthetic credentials are intentionally present for detection tests; never use real credentials.
- The Log4j image is intentionally vulnerable and must not be deployed.
- SAST rules and CVE databases have coverage limits; a green run is not proof of complete security.
- Docker tags and GitHub Actions references should be pinned to immutable digests or commit SHAs for stronger supply-chain assurance.
- Syft SBOM generation and OWASP ZAP DAST are planned, not implemented in the workflows described here.

## 👤 Author

**Mohamed Anis Taktak**  
Master Cybersecurity · Application Security · DevSecOps  
GitHub: [Anis2tak](https://github.com/Anis2tak)

🔐 **Security gates are meaningful only when safe code passes, unsafe fixtures are rejected, and the evidence is reproducible.**
