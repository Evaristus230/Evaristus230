# Okwor Chidubem Evaristus

**IT Support · Help Desk · Desktop Support**

> An empty log does not mean a healthy application.

I troubleshoot Windows endpoints, and I write down what I find: the symptom, the
evidence, what that evidence rules out, and what would count as proof the fix
actually worked.

[okwor4chidubem@gmail.com](mailto:okwor4chidubem@gmail.com) · [LinkedIn](https://www.linkedin.com/in/okwor-evaristus-a83273147/)

---

## The project

### [Device Manager & Drivers](https://github.com/Evaristus230/device-manager-and-drivers)

**A real Code 10 fault, diagnosed end to end and published with the evidence.**

An onboard Intel I219-V Ethernet controller that fails to start on every boot:
44 driver failures since the OS was installed, a 2015 in-box Microsoft driver,
no OEM package in the driver store, and no NDIS miniport ever registered.

| Inside the repository | |
|---|---|
| `incident-report.md` | 23 KB: symptom → investigation → differential diagnosis → remediation ladder → verification criteria → prevention |
| `evidence/` | Six screenshots captured by script, raw `pnputil` output, the `setupapi.dev.log` driver-selection excerpt, and a JSON export |
| `scripts/` | A read-only collector that prints a report and exports JSON, and the self-elevating capture script |

What makes it worth reading: most portfolio troubleshooting is a screenshot of a
fix. This one shows the reasoning — including the four candidate causes the
evidence *could not* separate, and the parts that were never tested.

The fix is not applied. The report says so plainly rather than presenting an
unverified remediation as a result.

---

## Skills

| Area | What I actually use |
|---|---|
| **Windows support** | Device Manager and problem codes, driver store and INF inspection, `pnputil`, `setupapi.dev.log`, Event Viewer and event correlation, service and startup triage, user accounts, printers, backups |
| **PowerShell** | WMI/CIM queries, P/Invoke, window automation, scripted evidence capture, JSON export |
| **Networking** | IP addressing, DNS and DHCP fundamentals, `netsh`, adapter and miniport state, NDIS, packet capture |
| **Linux** | Command line, systemd and journald, log and evidence collection, process and memory analysis |
| **Documentation** | Incident reports to service-desk escalation standard, reproducible evidence capture |

The Device Manager lab is the public evidence for the Windows, PowerShell,
networking and documentation rows. The Linux row comes from lab work I have not
published yet.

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
