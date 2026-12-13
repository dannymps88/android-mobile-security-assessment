# Validation and evidence register

Evidence consists of sanitised operator observations and device-reported terminal output collected during the assessment. It is not independently acquired forensic evidence.

## Evidence register

| ID | Evidence | Result / source |
|---|---|---|
| EV-001 | Device identification | Android 14; September security patch; October Play system update (manual) |
| EV-002 | Software update screen | Up to date reported (manual) |
| EV-003 | Authentication | PIN and fingerprint; Extend Unlock off (manual) |
| EV-004 | Application protection | Play Protect green; scan dated 13 December; no threats reported |
| EV-005 | Unknown app installation | One alternative store allowed |
| EV-006 | Standard permissions | Owner review found no apparent unnecessary access |
| EV-007 | Accessibility inventory | Four listed services; activation checked later |
| EV-008 | Device administrators | None active reported |
| EV-009 | Notification access | Three recognised applications |
| EV-010 | Network settings | Automatic Private DNS; VPN configured; nearby scanning on |
| EV-011 | Developer options baseline | Not visible; initial debugging status not independently verified |
| EV-012 | Data protection settings | Password visibility on; no SD card; optional secure folder unused |
| EV-013 | User certificate store | No entries reported |
| EV-014 | Lost-device protection | Find Hub on; three theft controls off |
| EV-015 | Account security | Two-step verification on; recovery email unverified; unfamiliar sessions |
| EV-016 | Session investigation | One legitimate TV device identified; second session unverified |
| EV-017 | Diagnostic tool | ADB 1.0.41; platform tools 34.0.5-debian |
| EV-018 | USB troubleshooting | Samsung USB detection and authorised ADB connection |
| EV-019 | Platform security | Encryption, verified boot, lock state and SELinux corroborated |
| EV-020 | Package inventory | 482 total, 433 system, 49 third-party |
| EV-021 | Special access | Accessibility disabled, 3 notification listeners, 6 overlay allowances |
| EV-022 | System settings | Secure build configuration; wireless debugging disabled; password key inconclusive |
| EV-023 | Network settings | No explicit VPN lockdown or always-on VPN values at baseline |
| EV-024 | Build and privacy | user, release-keys, locked; sensitive notifications allowed |
| EV-025 | Backup restoration | Corrected query returned null; inconclusive |
| EV-026 | Post-change checks | Notification privacy, always-on VPN, lockdown and wireless debugging matched expectations |
| EV-027 | Session closure | No ADB devices listed after server restart |

## Selected technical evidence

| Diagnostic | Observed baseline |
|---|---|
| Storage encryption state | encrypted |
| Encryption type | file |
| Verified Boot state | green |
| Bootloader flash lock | 1 |
| SELinux enforcement | Enforcing |
| Build type | user |
| Build tags | release-keys |
| Verified boot device state | locked |
| Accessibility enabled | 0 |
| Enabled accessibility services | null |
| Total / system / third-party package counts | 482 / 433 / 49 |

## Post-change validation

| Property | Baseline | Final | Interpretation |
|---|---|---|---|
| Sensitive notification content | 1 | 0 | Hidden |
| Always-on VPN app | null | Configured VPN package (redacted) | Configured |
| VPN lockdown | null | 1 | Enabled |
| Wireless debugging | 0 | 0 | Remained disabled at last query |

The baseline VPN settings were also confirmed manually. The four final results match the expected configuration, not independently tested traffic behaviour.

Final session evidence:

```text
List of devices attached
```

No entries followed the header. This corroborates session closure only. Password visibility and backup restoration returned null under the queried keys, so no technical conclusion was drawn from those values. Public evidence omits device identifiers and private package listings.