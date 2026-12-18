# Dummy Backend Project — DevSecOps & CI/CD Lab

A hands-on sandbox repository for learning **DevSecOps fundamentals** and **CI/CD security pipelines** using GitHub Actions.

## Purpose

Instead of being a production application, this repository acts as a controlled test target ("crash-test dummy") for practicing how to:
- Catch security vulnerabilities automatically before code reaches `main` (Shift Left)
- Stack multiple layers of automated checks (Defense in Depth)
- Enforce quality and security gates with Pull Requests and Branch Rulesets

## Repository Structure

```text
.
├── .github/
│   └── workflows/
│       ├── ci.yml          # Compiles code with strict warnings & memory sanitizers
│       └── semgrep.yml     # Runs Semgrep SAST (custom + baseline rules) & uploads SARIF
├── .semgrep/
│   └── rules.yaml          # Custom Semgrep rules banning unsafe C/C++ string functions
├── src/
│   └── vulnerable.cpp      # Sample C++ target used to test SAST & memory safety checks
├── .gitignore
└── README.md
```

## CI/CD & Security Checks

Every push and Pull Request to `main` runs the following automated checks:

| Workflow | Job | What It Checks |
| :--- | :--- | :--- |
| `ci.yml` | **Build & Sanitizer Test** | Compiles with `-Wall -Wextra -Wpedantic -Werror` and runs with AddressSanitizer + UBSan (`-fsanitize=address,undefined`) to catch compiler warnings and runtime memory errors. |
| `semgrep.yml` | **Code Security Audit** | Runs Semgrep SAST using both custom rules (`.semgrep/`) and the `p/c` ruleset, failing on findings and uploading SARIF results to GitHub's **Security → Code scanning** tab. |

## Running Locally (Linux / WSL)

```bash
g++ -std=c++17 -Wall -Wextra -Wpedantic -Werror -fsanitize=address,undefined src/vulnerable.cpp -o app
./app
```

## DevSecOps Learning Roadmap

- [x] **Phase 1: Core CI & SAST Gates** — Repo structure, Build + Sanitizer CI, hardened Semgrep workflow with SARIF upload, and `main` branch protection ruleset
- [ ] **Phase 2: Minimal Backend + Container** — Add a small HTTP API with dependencies and a `Dockerfile`
- [ ] **Phase 3: Core Scanners** — Secret scanning (Gitleaks), SCA (Dependabot + Trivy/OSV), and Dockerfile/image scanning (Hadolint + Trivy)
- [ ] **Phase 4: CD & Supply Chain Security** — Publish to GHCR, generate SBOMs, and sign images with Cosign
- [ ] **Phase 5: DAST** — Run OWASP ZAP baseline scans against the containerized service in CI