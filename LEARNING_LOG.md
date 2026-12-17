# Project Status & Learning Log

## Current Milestone: Week 1 — Observability Foundations (Assignment 1)
- **Objective:** End-to-end telemetry pipeline (traces, metrics, logs) into Splunk ES and Grafana OSS, with evidence in `Assignment1/Evidence/`.
- **Why It Matters:** When a payment fails at 2 AM, telemetry is the only witness. Proving what happened, with what identity, using what code is the job.
- **Correction:** An earlier version of this log described a Week 1 Day 1 SBOM/FastAPI/Syft lab. That did not match the README roadmap and was never started. SBOMs belong to Week 2.

## Terminal Session Log

### 2026-12-17: Lab 1.1, Environment Audit, Grafana Install, Exposure Hardening
**Built / ran**
- Audited the Ubuntu lab VM (`soclab`): 2 vCPU, about 1.4 GB free RAM, 16 GB free disk, splunkd running.
- Installed Grafana OSS 13.4.0 from the official APT repo, enabled the service, changed the default admin password. `/api/health` reports database ok.

**Findings**
- OS is Ubuntu 26.04.1 LTS (`resolute`), not 24.04 as the README states. README needs correcting.
- Before hardening, four services listened on all interfaces: postgres 5432, splunkd 8000 (Web) and 8089 (management), grafana 3000.
- UFW was inactive. The Fedora host reached all four ports over the libvirt bridge (VM `192.168.122.23`, host `192.168.122.1`, network mode host-only). Severity: moderate. Exposure limited to the bridge, but no second defensive layer.

**Remediation (UFW on VM)**
- Default deny incoming, allow outgoing. Allow from `192.168.122.1` only: 22, 3000, 8000. Ports 5432 and 8089 intentionally not allowed.

**Verification (from Fedora host, `nc -vz -w 3`)**

| Port | Before | After |
|---|---|---|
| 3000 | connected | connected (intended) |
| 8000 | connected | connected (intended) |
| 5432 | connected | TIMEOUT (blocked) |
| 8089 | connected | TIMEOUT (blocked) |

- `ufw status numbered` shows three rules, all scoped to `192.168.122.1`. Host bridge address confirmed with `ip addr show virbr0`.
- A timeout and not "refused" means packets are dropped silently, which is the expected default-deny behavior.

**Errors hit**
- Ran `ip addr show virbr0` on the VM; the bridge exists only on the Fedora host.
- First `ss -tlnp` run without sudo hid process names; rerun with sudo showed owners.
- `grep` for `listen_addresses` in a guessed Postgres path returned nothing.

**Shaky concepts**
- Layers of defense (application, host firewall, network).
- Password hash vs secret; Grafana's `grafana.db` is a database, not a secrets file.
- Which machine a command belongs on (host vs VM).

**Postgres investigation (closed)**
- The listener on 5432 is Splunk's bundled database, not a system PostgreSQL. Evidence: `/proc/3260/exe` -> `/opt/splunk/bin/postgres`, owner `splunk`, same parent PID as Splunk's supervisor/pgbouncer/traefik, and `-h 0.0.0.0` appears in Splunk's own launch flags. No `postgresql.service` and no `postgres` OS user exist.
- Control: host firewall (already applied). Vendor internals are not edited at the application layer.
- Evidence hygiene: the process command line contains an encrypted passphrase argument. Redact before saving to `Evidence/`.

**Secrets (closed)**
- `/logins/` does not exist; no plaintext secrets file. `/etc/grafana/grafana.ini` is `rw-r-----` root:grafana (others have no access). `grafana.db` holds the password hash, users, tokens, and data source credentials, so it is never committed. `.gitignore` must include `*.db`, `secrets*`, `.env`.

**Open items**
- RAM split: Splunk and Grafana stay in the VM (3 GB allocated); sample app and OTel Collector run on the Fedora host in Podman. Needs `free -h` from host, and later a firewall exception for Splunk HEC 8088 from `192.168.122.1`.
- Learner level note: beginner in networking and Linux. Explain commands before running them.

## Tutor Review & Next Brief
### Lab 1.1: PASSED (exposure hardening verified with before/after evidence)

### Next Lab Brief: Lab 1.2, First Telemetry Through an OTel Collector (Fedora host, Podman)
**Goal:** run an OpenTelemetry Collector in a container on the host, send it one hand-made trace, and see that trace in the Collector's output.

**Why it matters:** the Collector is the single doorway all telemetry passes through. If you can prove one trace went in and came out with its trace ID intact, you have the foundation for following a failed payment across services.

**Steps**
1. On the host, run `free -h` and `podman --version`. Save both outputs to `Assignment1/Evidence/`.
2. Create `Assignment1/otelcol.yaml` with an OTLP receiver (ports 4317 gRPC, 4318 HTTP), the `debug` exporter at `verbosity: detailed`, and traces/metrics/logs pipelines connecting them.
3. Pick a pinned Collector image tag from Docker Hub (not `latest`). Record the tag; this is a supply-chain habit.
4. Run it with Podman, publishing ports to `127.0.0.1` only, and mounting the config with the `:Z` flag (needed for SELinux on Fedora).
5. Send one trace with `curl` to `http://127.0.0.1:4318/v1/traces` using a JSON payload with a 32-hex-character trace ID.
6. Find that exact trace ID in the Collector's terminal output.

**Evidence to save:** the config file, the run command, the curl command, and the log lines showing your trace ID.

**Recall questions**
- Why publish the ports to `127.0.0.1` and not all interfaces? Which of today's three defensive layers does that belong to?
- What would you lose if the Collector crashed for 10 minutes: traces, metrics, or logs? Which can be recovered?
