# Verification & Observability for Modern AI-Built Systems

A 30-day hands-on engineering portfolio demonstrating how to instrument, secure, verify, and audit modern applications across **Software Development, Cybersecurity, and Observability**.

## Core Thesis
Modern engineering teams can generate code and deploy AI agents quickly—the real bottleneck is proving **what happened, with what identity, using what code, and at what cost** when systems fail or get attacked.

## Lab Architecture
- **Application Stack:** Python Backend + JavaScript (Vite + Node) Frontend
- **Telemetry & SIEM:** OpenTelemetry Collector → Splunk Enterprise Security (ES) + Grafana OSS
- **Host / VM Environment:** Fedora Linux Host + Ubuntu 24.04 Lab VM

---

## 30-Day Roadmap & Deliverables

### Week 1: Observability Foundations
- [ ] **Assignment 1:** End-to-end telemetry pipeline (Traces, Metrics, Logs) into Splunk ES & Grafana
- [ ] **SLO & Alerting:** User journey SLI/SLO definition, error budget tracking, and alert verification
- [ ] **Controlled Failure Lab:** Fault injection and root-cause triage using telemetry alone
- *Report & Evidence:* `/Assignment1/`

### Week 2: Software Supply Chain Security
- [ ] Generate CycloneDX/SPDX SBOMs with **Syft** and scan vulnerabilities with **Grype / Trivy**
- [ ] Pin all dependencies and automate updates via **Dependabot / Renovate**
- [ ] Sign build artifacts with **Sigstore / Cosign** and publish a 1-page provenance note

### Week 3: Non-Human Identity & Secrets Management
- [ ] Eliminate static secrets; implement short-lived **OIDC** tokens in CI/CD
- [ ] Workload identity fundamentals with **SPIFFE / SPIRE**
- [ ] End-to-end tool/agent audit logging correlated by Identity + Trace ID

### Week 4: Platform Engineering, Post-Quantum Crypto & FinOps
- [ ] Golden Path repository template (OTel + SBOM + Signing + OIDC built in)
- [ ] Cryptographic inventory (TLS, JWT, hashing) and Post-Quantum Cryptography (PQC) migration plan
- [ ] Cost observability: attributing request and compute cost per service

---

## Repository Structure
```text
├── Assignment1/
│   ├── Evidence/          # Screenshots, terminal outputs, configs
│   └── Report.md          # Formal Week 1 engineering report
├── LEARNING_LOG.md        # Daily lab progress and troubleshooting notes
└── README.md              # Portfolio overview
```
