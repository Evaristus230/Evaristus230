# Okwor Chidubem Evaristus

**IT Support · Help Desk · Desktop Support**

> An empty log does not mean a healthy application.

I troubleshoot Windows endpoints, and I write down what I find: the symptom, the
evidence, what that evidence rules out, and what would count as proof the fix
actually worked.

Every project below is built that way. Either a real fault on a real machine, or
a lab scenario labelled as a lab scenario — with the reports, scripts and raw
command output committed next to the write-up, so a reader can check the
reasoning instead of taking my word for it.

[okwor4chidubem@gmail.com](mailto:okwor4chidubem@gmail.com) · [LinkedIn](https://www.linkedin.com/in/okwor-evaristus-a83273147/)

---

## Featured

### 1. [Device Manager & Drivers](https://github.com/Evaristus230/device-manager-and-drivers)

**A real Code 10 fault, diagnosed end to end and published with the evidence.**

An onboard Intel I219-V Ethernet controller that fails to start on every boot:
44 driver failures since the OS was installed, a 2015 in-box Microsoft driver,
no OEM package in the driver store, and no NDIS miniport ever registered.

| Inside the repo | |
|---|---|
| `incident-report.md` | 23 KB: symptom → investigation → differential diagnosis → remediation ladder → verification criteria → prevention |
| `evidence/` | Six screenshots captured by script, raw `pnputil` output, the `setupapi.dev.log` driver-selection excerpt, and a JSON export |
| `scripts/` | A read-only collector that prints a report and exports JSON, and the self-elevating capture script |

What makes it worth reading: most portfolio troubleshooting is a screenshot of a
fix. This one shows the reasoning, including the four candidate causes the
evidence *could not* separate, and says plainly which parts were never tested.

### 2. [Windows 11 IT Support — Lab Series](https://github.com/Evaristus230/windows-11-it-support)

The index for a series of Windows 11 endpoint labs, each in its own repository,
plus the shared method and evidence conventions every lab follows.

### 3. [Windows Support Toolkit](https://github.com/Evaristus230/windows-support-toolkit)

A PowerShell diagnostic that collects system, disk, service, event log and
network state into a single HTML report and a JSON export. Built for the first
five minutes of a ticket: gather everything once, then read.

### 4. [IT Support Troubleshooting Lab](https://github.com/Evaristus230/it-support-troubleshooting-lab)

A local practice dashboard of fictional Windows, Linux and AWS access cases,
each written up through triage, evidence, documentation and escalation.

### 5. [Windows Endpoint Security Lab](https://github.com/Evaristus230/windows-endpoint-security-lab)

A documented Windows workstation baseline, a bounded event review against that
baseline, and a fictional incident-response tabletop. Scope is stated up front:
one workstation, simulated scenario.

### 6. [AWS IAM Hygiene Auditor](https://github.com/Evaristus230/aws-iam-hygiene-auditor)

A read-only PowerShell audit of an AWS account: root MFA status, stale access
keys, wildcard policies and trust relationships, scored into a report. It only
calls `Get`/`List` APIs, so it is safe to point at an account.

---

## All projects

### Windows and service desk

| Project | What it is |
|---|---|
| [device-manager-and-drivers](https://github.com/Evaristus230/device-manager-and-drivers) | Real Code 10 fault on an Intel I219-V, full incident write-up and scripted evidence |
| [windows-11-it-support](https://github.com/Evaristus230/windows-11-it-support) | Lab series index: method, conventions, published labs |
| [windows-support-toolkit](https://github.com/Evaristus230/windows-support-toolkit) | PowerShell collector → HTML + JSON health report |
| [it-support-troubleshooting-lab](https://github.com/Evaristus230/it-support-troubleshooting-lab) | Simulated service desk cases: triage, evidence, escalation |
| [windows-endpoint-security-lab](https://github.com/Evaristus230/windows-endpoint-security-lab) | Workstation baseline, event review, incident tabletop |

### Cloud

| Project | What it is |
|---|---|
| [aws-iam-hygiene-auditor](https://github.com/Evaristus230/aws-iam-hygiene-auditor) | Read-only IAM audit: root MFA, stale keys, wildcard policies, trust policies |
| [Aws-cloud-support-project-01](https://github.com/Evaristus230/Aws-cloud-support-project-01) | AWS foundations and account operations, worked through on the CLI |
| [nessus-report-parser](https://github.com/Evaristus230/nessus-report-parser) | Parses `.nessus` scan files into a findings CSV and a Markdown summary |

### Security labs and tooling

| Project | What it is |
|---|---|
| [Nessus-Lab-Scan-Project](https://github.com/Evaristus230/Nessus-Lab-Scan-Project) | Vulnerability assessment of a 5-host lab network, with triage of the findings |
| [cyber-lab-env](https://github.com/Evaristus230/cyber-lab-env) | Docker-based pentest lab: Juice Shop, ZAP, Portainer |
| [wireshark-traffic-simulator](https://github.com/Evaristus230/wireshark-traffic-simulator) | Python generator of realistic credential traffic for packet-analysis practice |
| [cyber-tutorials](https://github.com/Evaristus230/cyber-tutorials) | Step-by-step lab guides, written up from the lab environment |
| [http-status-inspector](https://github.com/Evaristus230/http-status-inspector) | Groups HTTP responses during directory discovery so 403s are not mistaken for dead ends |

---

## Skills

| Area | What I actually use |
|---|---|
| **Windows support** | Device Manager and problem codes, driver store and INF inspection, `pnputil`, `setupapi.dev.log`, Event Viewer, service and startup triage, user accounts, printers, backups |
| **Scripting** | PowerShell (WMI/CIM, P/Invoke, HTML report generation), Bash, Git |
| **Linux** | Command line, systemd and journald, log and evidence collection, process and memory analysis |
| **Networking** | IP addressing, DNS and DHCP fundamentals, `netsh`, adapter and miniport state, packet capture |
| **Cloud** | AWS IAM, CLI, account operations, cost and access hygiene |
| **Security** | Nessus scanning and triage, endpoint baselining, incident documentation |

---

## How I work

**Evidence over assertion.** A claim belongs in a write-up only if a screenshot,
a log line, a command output or a registry value backs it. If it is not in the
evidence folder, it does not go in the report.

**Reproducible capture.** Screenshots and diagnostics are produced by scripts
that are committed with the write-up, so results can be regenerated and audited.

**Honest status.** A project that is diagnosed but not yet fixed says so. An
unverified fix is not a fix, and "it worked when I tried it" is not verification.

**Nothing personal is committed.** No host names, serial numbers, MAC addresses,
licence keys, account names or user profile paths. Where a capture cannot avoid
one, it is redacted and the redaction is stated in the project's own notes.

---

## Education

Bachelor of Science in Computer Science — Michael Okpara University of
Agriculture, Umudike, Nigeria.

---

*Open to entry-level IT support, help desk and desktop support roles. The fastest
way to judge the work is to open
[`device-manager-and-drivers`](https://github.com/Evaristus230/device-manager-and-drivers)
and read the incident report.*
