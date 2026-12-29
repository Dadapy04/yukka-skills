---
name: anthropic-cybersecurity-skills
description: Index skill for the Anthropic Cybersecurity Skills library — 818 production-grade cybersecurity procedures across 34 domains (cloud, SOC, threat hunting, forensics, malware analysis, red teaming, web/API, AI security, blockchain, and more), each mapped to MITRE ATT&CK, NIST CSF 2.0, MITRE ATLAS, D3FEND, NIST AI RMF, and MITRE F3. Use when a security task needs a specific procedure (e.g. Kerberoasting detection, memory forensics, cloud audit, LLM red-teaming): look up the matching sub-skill in INDEX.md, then read its full SKILL.md in the source repo before acting. NOT for unauthenticated/unauthorized testing — authorized testing, defense, research, and education only.
---

# Anthropic Cybersecurity Skills (Index Skill)

> **⚠️ COMMUNITY PROJECT — NOT an official Anthropic product.** This is an independent, community-created library by mukul975 (https://github.com/mukul975/Anthropic-Cybersecurity-Skills, Apache-2.0). It is **not affiliated with, endorsed by, or produced by Anthropic PBC**, despite the name. Do not present it as Anthropic's work.

> **🔐 AUTHORIZED USE ONLY.** The library deliberately includes offensive and dual-use techniques (red-team C2, phishing simulation, exploitation, credential access). Use them **only against systems you own or have explicit written permission to test**, within a signed rules of engagement and all applicable laws. Never use a sub-skill against a target the user has not named and authorized. For bug-bounty work this skill is a procedure reference only — scope, gate/fee, and submit rules still come from Yukka's own skills (`agentic-bug-hunter`, `security-audit-hunt`, `bounty_gate_fee_check`); never submit anything without his explicit approval for that specific submission.

## What this is

- **818 skills, 34 security domains, 6 framework mappings** (MITRE ATT&CK v19.1 — 805/818 mapped; NIST CSF 2.0; MITRE ATLAS; MITRE D3FEND; NIST AI RMF; MITRE F3 — 94 fraud-relevant skills). Format follows the agentskills.io open standard: each sub-skill is one flat directory with `SKILL.md` (YAML frontmatter + procedure), `references/`, `scripts/` (usually `scripts/agent.py`), and often `assets/`.
- **Source repo (cloned shallow, read-only reference):** `~/workspace/research/anthropic-cybersecurity-skills/` — 49 MB, 4,532 files. Do NOT copy all 818 skills into `~/workspace/custom-skills/`; this one index skill routes to them.
- **Full sub-skill list:** `INDEX.md` in this directory (818 entries grouped by subdomain, generated from `index.json` + frontmatter). Machine-readable master list: `~/workspace/research/anthropic-cybersecurity-skills/index.json` (fields: `name`, `description`, `domain`, `path`).

## Relationship to Yukka's existing skills (NOT duplicates)

- `agentic-bug-hunter` — Yukka's own bounty-hunting playbook (recon → PoC → report, 7-Question Gate, Foundry PoC). Use it for **bounty hunting workflow and submission decisions**.
- `security-audit-hunt` — structured audit-run playbook (coverage waves, `findings.json`). Use it for **running an audit**.
- This library — a **procedure catalogue**: when either of the above says "now do X" (e.g. "hunt Kerberoasting", "triage a memory dump", "audit S3 permissions"), look up the matching sub-skill here for the exact commands, tools, and verification steps. It adds breadth (34 domains, incl. SOC, forensics, OT/ICS, compliance) that the two home-grown skills do not cover. It does NOT replace their gate/fee/submit rules.

## When to use

- A security task needs a concrete procedure: detection, forensics, hardening, audit, compliance, incident response, malware triage, cloud/K8s review, AI/LLM red-teaming, phishing investigation.
- Choosing between procedures: the sub-skill description states when it fires and what it is *not* for — read it before picking.
- Do NOT use as a shortcut to skip authorization: if the task is offensive (exploitation, credential access, phishing simulation, C2), confirm authorization first, same as any other skill.

## How to call a sub-skill (workflow)

1. **Find it.** Search the index by keyword:
   ```bash
   grep -i "<keyword>" ~/workspace/custom-skills/anthropic-cybersecurity-skills/INDEX.md
   # or structured search over the master index:
   jq -r '.skills[] | select(.description | test("<keyword>"; "i")) | .name' \
     ~/workspace/research/anthropic-cybersecurity-skills/index.json
   # list all skills in one subdomain:
   ls ~/workspace/research/anthropic-cybersecurity-skills/skills/ | grep -i "<word>"
   ```
2. **Read the full procedure** before running anything — never act from the one-line description alone:
   ```bash
   cat ~/workspace/research/anthropic-cybersecurity-skills/skills/<skill-name>/SKILL.md
   # supporting material lives beside it:
   ls ~/workspace/research/anthropic-cybersecurity-skills/skills/<skill-name>/references/ \
      ~/workspace/research/anthropic-cybersecurity-skills/skills/<skill-name>/scripts/
   ```
3. **Check its prerequisites** (the "Prerequisites" section of the sub-skill: tools, access, logs). Install only what that sub-skill names, and only lightweight, named tools — no blind `setup.sh`, no `sudo`/`apt`, no `curl | sh`.
4. **Run the procedure** exactly as written (real commands, flags, and verification steps are in the sub-skill). Record what ran and what it returned; a finding is only real if the sub-skill's own Verification section passes.
5. **Framework mapping** (for reporting): `~/workspace/research/anthropic-cybersecurity-skills/mappings/` (MITRE ATT&CK, NIST CSF, OWASP, `attack-navigator-layer.json`) and `docs/mitre-f3-mapping.md`.

## Domain index (34 domains, counts from README)

| Domain | Skills | Key capabilities |
|---|---|---|
| Cloud Security | 66 | AWS, Azure, GCP hardening · CSPM · cloud attack emulation · cloud forensics |
| SOC Operations | 63 | Playbooks · escalation workflows · Graph-log detection · tabletop exercises |
| Threat Hunting | 58 | Hypothesis-driven hunts · LOTL detection · EVTX hunting · fleet hunting |
| Threat Intelligence | 52 | STIX/TAXII · MISP · OpenCTI · feed integration · actor profiling |
| Web Application Security | 46 | OWASP Top 10 · SQLi · XSS · SSRF · deserialization |
| Network Security | 43 | IDS/IPS · firewall rules · VLAN segmentation · traffic analysis |
| Digital Forensics | 41 | Disk imaging · memory forensics · Hayabusa/KAPE/Plaso timelines |
| Identity & Access Management | 40 | Entra ID/ROADtools · device-code phishing · PAM · zero trust identity |
| Malware Analysis | 39 | Static/dynamic analysis · reverse engineering · sandboxing |
| Red Teaming | 35 | ADCS/Certipy · BloodHound CE · Sliver/Havoc C2 · NTLM relay |
| Container Security | 33 | K8s RBAC · image scanning · Falco · container escape |
| OT/ICS Security | 29 | Modbus · DNP3 · IEC 62443 · historian defense · SCADA |
| API Security | 28 | GraphQL · REST · OWASP API Top 10 · WAF bypass |
| Incident Response | 26 | Breach containment · ransomware response · IR playbooks |
| Vulnerability Management | 25 | Nessus · scanning workflows · patch prioritization · CVSS |
| Penetration Testing | 23 | Network · web · cloud · mobile · NetExec lateral movement |
| DevSecOps | 18 | CI/CD security · Trivy IaC/image scanning · code signing |
| Zero Trust Architecture | 18 | BeyondCorp · CISA maturity model · microsegmentation |
| Endpoint Security | 17 | EDR · LOTL detection · fileless malware · persistence hunting |
| Phishing Defense | 16 | Email authentication · BEC detection · phishing IR |
| Cryptography | 16 | TLS · Ed25519 · post-quantum migration · key management |
| AI Security | 14 | LLM red-teaming (garak/PyRIT) · prompt injection · MCP/agentic security · guardrails |
| Mobile Security | 13 | Android/iOS analysis · mobile pentesting · MDM forensics |
| Ransomware Defense | 13 | Precursor detection · response · recovery · encryption analysis |
| Compliance & Governance | 10 | NIST 800-30/RMF · CMMC · HIPAA · TPRM · CIS benchmarks |
| Supply Chain Security | 8 | SBOMs · dependency confusion · malicious-package triage · SLSA/Sigstore |
| Threat Detection | 7 | Credential dumping · golden-ticket forgery · pass-the-ticket · LOLBAS · UEBA insider signals |
| Hardware & Firmware Security | 6 | CHIPSEC/UEFI audit · Secure Boot bypass · TPM attestation · bootkit hunting |
| Deception Technology | 6 | Honeytokens · canarytokens · breach detection |
| Blockchain Security | 2 | Ethereum smart-contract vulnerabilities · Foundry audit workflows |
| Wireless Security | 2 | Bluetooth Low Energy attack detection · BLE security assessment |
| Privacy Compliance | 2 | GDPR data-subject access requests · privacy impact assessments |
| Data Protection | 1 | Data loss prevention with Microsoft Purview |
| Purple Team | 1 | Atomic Red Team purple-team testing |

Subdomain counts (from frontmatter, may differ slightly from the README table because several subdomains roll up into one domain): `cloud-security` 66, `threat-hunting` 58, `threat-intelligence` 52, `network-security` 43, `web-application-security` 42, `digital-forensics` 41, `malware-analysis` 39, `identity-access-management` 37, `soc-operations` 35, `red-teaming` 33, `container-security` 33, `security-operations` 28, `ot-ics-security` 28, `api-security` 28, `incident-response` 26, `vulnerability-management` 25, `penetration-testing` 21, `devsecops` 18, `zero-trust-architecture` 17, `endpoint-security` 17, `cryptography` 16, `phishing-defense` 15, `ai-security` 14, `mobile-security` 13, `ransomware-defense` 13, `compliance-governance` 10, `supply-chain-security` 8, `threat-detection` 7, `deception-technology` 6, plus small groups (hardware/firmware, application-security, blockchain, wireless, offensive-security, privacy, data-protection, purple-team, etc.) — see `INDEX.md` for the full breakdown.

## Example lookups

- Suspicious memory dump → `grep -i "memory" INDEX.md` → e.g. `analyzing-memory-dump-with-volatility` (read its SKILL.md, run the named Volatility3 plugin).
- Phishing email → `grep -i "phish" INDEX.md` → `analyzing-email-headers-for-phishing-investigation`, `detecting-phishing-emails`.
- Cloud audit → `grep -i "s3\|cis benchmark" INDEX.md` → `auditing-aws-s3-bucket-permissions`, `auditing-cloud-with-cis-benchmarks`.
- Smart-contract audit → `blockchain-security` has only 2 skills here; for bounty-grade Web3 hunting prefer `agentic-bug-hunter` / `security-audit-hunt` and use these two as supplementary procedures.
- LLM / agent security → `ai-security` (14): prompt injection, garak/PyRIT red-teaming, MCP/agentic security.

## Input / output

- **Input:** a security task + (for offensive work) proof of authorization; a keyword or subdomain to look up.
- **Output:** the named sub-skill's procedure executed step by step, with its Verification section as the pass/fail bar; findings reported with the framework IDs the sub-skill cites (ATT&CK technique, CSF function).

## Limitations

- Catalogue quality varies by skill (community-contributed, 818 authors' worth); a sub-skill's commands may reference tool versions that have moved on — verify the tool exists (`--help`) before trusting a long procedure.
- No runtime is installed by this skill: each sub-skill's tools (Volatility3, Sigma, BloodHound, garak, etc.) are installed per-task, only when needed.
- `index.json` was generated by the repo (`tools/generate-index.py`); if the repo is re-cloned newer, regenerate `INDEX.md` from it the same way.
- License: Apache-2.0 (see `~/workspace/research/anthropic-cybersecurity-skills/LICENSE`).

## Safety rules (binding)

- Authorized testing / defense / research / education only. No testing of systems Yukka does not own or lack written permission for. No submitting findings, no exploit against live production, no credential use beyond the authorized engagement — same standing rules as `agentic-bug-hunter`.
- If a sub-skill's procedure conflicts with Yukka's standing rules (e.g. it suggests mainnet/production testing, or paying for a tool), the standing rule wins; report the conflict instead of following the sub-skill.
