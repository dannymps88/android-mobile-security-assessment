# Final assessment report

**Project 03 | Android Mobile Security Assessment & Hardening**  
**Assessment date:** 13 December 2026

## Executive summary
A configuration-based assessment of a personally owned Android smartphone was conducted using manual security settings and read-only ADB diagnostics from Kali Linux. The assessed device reported active file-based encryption, a green Verified Boot state, locked bootloader and enforcing SELinux. The assessment identified two Medium and three Low findings, all addressed through configuration changes or session revocation. Additional privacy and connectivity improvements brought the total to ten changes.

## Assessment approach
Establish the baseline, compare observed settings with a defensible secure configuration, review contextual risk, obtain owner approval, apply manual changes and validate available properties. No attack simulation, exploitation or external testing was conducted.

## Outcomes

| Metric | Result |
|---|---:|
| Evidence records | 27 |
| High findings identified | 0 |
| Medium findings identified | 2 |
| Low findings identified | 3 |
| Findings addressed | 5 |
| Individual changes | 10 |
| Changes corroborated by ADB | 3 |
| Changes confirmed manually | 7 |
| Final technical configuration checks matched | 4/4 |

## Findings and residual risk
Password visibility and sensitive notification content were restricted. Three additional anti-theft protections were enabled. An unrecognised account session was revoked, and recovery email verification was completed. Nearby scanning was disabled; continuous VPN configuration and lockdown were enabled.

The phone reported no available system update, but manufacturer patch currency was not independently verified. Overlay access and intentional alternative-store installation privileges remain review items. No compromise was confirmed.

## Follow-up recommendations
- Confirm ordinary application functionality, connectivity and VPN behaviour.
- Verify independent access to the recovery email and alternative account recovery options.
- Review manufacturer update availability periodically.
- Validate theft protection and VPN failover under controlled, non-disruptive conditions.
- Confirm temporary Developer options and USB debugging are disabled in device settings.
- Review high-privilege application permissions periodically and remove unused grants.

## Conclusion
The assessed configuration improved materially in privacy, account protection, theft protection and network control. Evidence confirms selected configuration changes and closure of the ADB session. The results are limited to observed settings and do not certify the device as vulnerability-free.

## Skills demonstrated
Mobile security architecture, Android endpoint hardening, Linux USB troubleshooting, ADB diagnostics, application inventory and permission review, evidence handling, qualitative risk assessment and remediation validation.

## Evidence handling
All results were reconstructed from the owner's assessment observations and terminal output. Unique identifiers, account details and private installed application listings were removed for publication. No live functional testing is claimed beyond the recorded diagnostic checks.