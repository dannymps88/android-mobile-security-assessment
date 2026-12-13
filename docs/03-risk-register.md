# Risk register

## Rating approach
Qualitative ratings reflect plausible impact and likelihood in the context of a personally owned device. Medium indicates meaningful exposure requiring attention; Low indicates a limited or conditional risk; Informational indicates a review item rather than a confirmed weakness. Ratings are contextual, not CVSS scores.

| ID | Finding | Severity | Recommended control | Final status |
|---|---|---|---|---|
| FIND-001 | Password characters temporarily visible | Low | Disable password visibility | Addressed; operator confirmed |
| FIND-002 | Three additional theft protection features disabled | Medium | Enable supported theft protection features | Addressed; operator confirmed, functionality untested |
| FIND-003 | Unrecognised account session | Low (provisional, revised) | Investigate and sign out if not recognised | Session revoked; operator confirmed |
| FIND-004 | Recovery email unverified | Low | Verify email and ensure independent recovery access | Email verified; independent access unverified |
| FIND-005 | Sensitive lock-screen notification content allowed | Medium | Hide sensitive content when locked | Addressed; ADB corroborated |

The unrecognised session was initially treated as a potentially more serious account issue. Investigation identified one legitimate television device; the remaining session could have been associated with it but was not confirmed. No account compromise was established.

## Observations

| ID | Observation | Decision |
|---|---|---|
| OBS-001 | Manufacturer patch currency not independently verified | Retain as unresolved; device reports up to date |
| OBS-002 | Intentional alternative-store installation privileges | Retained; review source authenticity |
| OBS-003 | Nearby device scanning enabled | Disabled |
| OBS-004 | Six explicit screen overlay allowances | Retained by owner; necessity of each grant not independently verified |
| OBS-005 | Always-on VPN and lockdown disabled | Both enabled and technically corroborated |

## Residual risk
No High findings were established in the assessed configuration scope. This is not a statement that the device contains no high-severity vulnerabilities. Patch availability, actual theft protection operation, recovery independence, VPN failover and routine application operation remain follow-up items.