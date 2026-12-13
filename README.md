# Android Mobile Security Assessment & Hardening

**Project 03 | Defensive cybersecurity portfolio | 13 December 2026**

## Executive summary

I conducted a structured security configuration assessment of a personally owned Samsung Galaxy A23 5G running Android 14, combining manual settings reviews with read-only Android Debug Bridge (ADB) diagnostics from a Kali Linux virtual machine.

The assessment examined operating system integrity, encryption, application permissions, account protection, connectivity and privacy. I identified five actionable findings, implemented ten security improvements and collected post-change evidence. This was an authorised defensive assessment, not an exploitation exercise.

## Results at a glance

| Metric | Result |
|---|---:|
| Evidence records | 27 |
| Installed packages | 482 |
| Third-party packages | 49 |
| System packages | 433 |
| Core security mechanisms reporting expected configuration | 4/4 |
| Findings addressed | 5/5 |
| Individual security improvements | 10 |
| Final ADB configuration checks matching expected results | 4/4 |

## Before and after

| Control | Baseline | After |
|---|---|---|
| Password character visibility | Enabled | Disabled |
| Theft Detection Lock | Off | On |
| Offline Device Lock | Off | On |
| Remote Lock | Off | On |
| Unrecognised account session | Active | Signed out |
| Recovery email | Unverified | Verified |
| Sensitive lock screen notifications | Allowed | Hidden |
| Nearby device scanning | On | Off |
| Always-on VPN | Off | On |
| Block connections without VPN | Off | On |

Seven of the changes were confirmed through manual operator observations; three were also corroborated by ADB configuration queries. Functional tests of anti-theft controls, VPN failover and normal application operation remain outstanding.

## Project documentation

- [Project brief and scope](docs/01-project-brief.md)
- [Investigation and security architecture](docs/02-investigation.md)
- [Risk register](docs/03-risk-register.md)
- [Remediation and change log](docs/04-remediation.md)
- [Validation and evidence register](docs/05-validation.md)
- [Final assessment report](docs/06-final-report.md)

## Skills demonstrated

Android endpoint security, Linux administration, USB passthrough troubleshooting, ADB diagnostics, application inventory analysis, permission auditing, file-based encryption, verified boot, SELinux, account security, risk classification, configuration hardening and evidence-based reporting.

## Ethics and limitations

Only my own device and account settings were reviewed. No rooting, authentication bypass, exploitation or third-party testing was performed. Results are based on device-reported properties, sanitised terminal excerpts and operator observations, not independent attestation. Manufacturer patch currency, recovery access, functional anti-theft behaviour and VPN failover remain unverified. The final ADB list was empty; this confirms no active ADB connection, not by itself that all debugging settings are disabled.

Unique identifiers, account information, personal application names and complete raw logs are excluded from this public repository.

## Portfolio

- [Project 01 – Isolated Penetration Testing Lab](https://github.com/dannymps88/penetration-testing-home-lab)
- [Project 02 – Home Network Security Assessment](https://github.com/dannymps88/home-network-security-assessment)
