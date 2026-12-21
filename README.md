# Security Data Lab

> Making security data reliable, usable and affordable: telemetry pipelines, OCSF normalization and detection-as-code.

I am a Data Engineer moving into **Security Data Engineering**. This repository is my public lab: every project, detection and note I build along the way, documented so that it can be reviewed and replayed.

## Why this lab?

Security teams don't lack data. They drown in it. The hard problems are data problems:

| Problem | What it looks like in a SOC |
|---|---|
| **SIEM costs explode** | Ingestion-based pricing forces teams to drop logs they would need during an investigation. |
| **Heterogeneous formats** | Sysmon, CloudTrail, Entra ID and EDR each speak their own schema, so every detection is rewritten per source. |
| **Log sources fail silently** | A collector stops, nobody notices, and the blind spot is only discovered after an incident. |
| **Detections are never tested** | Rules are written once, never replayed against a real attack, and break without anyone knowing. |

This lab tackles them with data engineering practices: open table formats, a common schema (OCSF), data quality monitoring and CI-tested detections.

## Projects

| Project | Goal | Status |
|---|---|---|
| [A. Security lakehouse](projects/a-security-lakehouse/) | End-to-end pipeline: ingestion → OCSF → Iceberg → SQL queries → Sigma detections in CI → ATT&CK coverage | ⚪ Planned |
| [B. Log source health](projects/b-log-source-health/) | Detect silent sources, delays and volume drops automatically | ⚪ Planned |
| [C. Full attack chain](projects/c-attack-chain/) | Replay initial access → privilege escalation → lateral movement → exfiltration, and detect every step | ⚪ Planned |
| [D. Sensitive data & lineage](projects/d-sensitive-data-lineage/) | Find PII (Presidio), propagate tags through lineage (OpenLineage, dbt), report who accesses what | ⚪ Planned |
| [E. Secure RAG pipeline](projects/e-secure-rag/) | Permission-aware retrieval, prompt injection detection, traceability | ⚪ Optional |

## Target architecture

```mermaid
flowchart LR
    subgraph Sources
        S1[Sysmon / Windows events]
        S2[AWS CloudTrail]
        S3[Linux auditd / auth.log]
    end
    subgraph Pipeline
        P1[Collect & route<br/>Vector / Cribl]
        P2[Normalize to OCSF<br/>+ enrichment]
        P3[Schema & quality checks]
    end
    subgraph Storage
        L1[(Iceberg tables<br/>object storage)]
    end
    subgraph Analytics
        Q1[DuckDB / Trino]
        D1[Sigma detections<br/>tested in CI]
        C1[ATT&CK coverage<br/>& source health]
    end
    S1 & S2 & S3 --> P1 --> P2 --> P3 --> L1 --> Q1
    Q1 --> D1
    Q1 --> C1
```

Design principles:

1. **Schema first.** Everything is normalized to OCSF before storage, so a detection is written once for all sources.
2. **Tiered storage.** Hot data where fast search is needed, everything else in cheap open-format storage that stays queryable.
3. **Detections are code.** Versioned, reviewed, tested against replayed attacks, and blocked in CI when they break.
4. **Observability of the pipeline itself.** A missing log is a security event.

## Detection catalog

Each detection ships with its Sigma rule, an atomic test that triggers it, and an [ADS](https://github.com/palantir/alerting-detection-strategy-framework) document (goal, blind spots, false positives, response).

| ATT&CK technique | Rule | Data source | Test | ADS | Result |
|---|---|---|---|---|---|
| T1558.003 Kerberoasting | _to do_ | Windows 4769 | Atomic Red Team T1558.003 | _to do_ | ⚪ |

## Roadmap

- [ ] Home lab: Windows VM with Sysmon, Linux VM with auditd, cloud account with budget alert
- [ ] Security fundamentals: networking, Windows and Active Directory attacks, cloud logs, MITRE ATT&CK
- [ ] 10 Sigma rules with ADS documents and atomic tests
- [ ] Detection-as-code pipeline in GitHub Actions
- [ ] OCSF mappings for Sysmon, CloudTrail and authentication logs
- [ ] Project A: security lakehouse with cost comparison against a classic SIEM
- [ ] Project B: log source health monitoring
- [ ] Project C: full attack chain detected end to end
- [ ] Project D: sensitive data scanner with lineage
- [ ] One technical write-up per finished project

### Certifications

- [ ] TryHackMe SOC Level 1
- [ ] TryHackMe SOC Level 2
- [ ] Cribl Certified User
- [ ] Cribl Certified Admin – Stream
- [ ] Security Blue Team CJDE (Certified Junior Detection Engineer)
- [ ] AWS Certified Security – Specialty or Microsoft SC-200

## Repository layout

```
projects/     one folder per project (A to E)
detections/   Sigma rules, tests and ADS documents
notes/        study notes, incident report mappings, reading notes
```

## Ethics & scope

- All attacks are simulated in an **isolated personal lab**.
- Datasets come from public sources (OTRF Security-Datasets, Splunk BOTS, CyberDefenders) or from my own lab.
- **No data from any client or employer** is used or published here.
- No secrets in the repository: credentials are read from environment variables.

## Contact

- LinkedIn: https://www.linkedin.com/in/jaberhe/
- GitHub: [@JaberHe](https://github.com/JaberHe)

## License

[MIT](LICENSE)
