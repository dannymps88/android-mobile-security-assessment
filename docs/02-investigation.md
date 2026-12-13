# Investigation and Android security architecture

## Diagnostic environment

```mermaid
flowchart LR
    H[Windows host] --> V[VirtualBox]
    V --> K[Kali Linux VM]
    K -->|Authorised USB diagnostics| A[Owned Android phone]
```

Initial ADB discovery returned no devices. Linux USB enumeration showed only virtual controllers and a virtual tablet. Configuring VirtualBox USB passthrough allowed the Samsung device to appear. ADB initially reported an unauthorised connection, then an authorised device after owner approval. USB debugging was temporary; wireless debugging remained disabled during the technical checks.

## Platform security

| Control | Observed device-reported result |
|---|---|
| Android release | 14 |
| Android security patch | 2026-09-05 |
| Google Play system update | 2026-10-01 (manual) |
| Software update screen | Up to date (manual) |
| Internal storage | Encrypted |
| Encryption type | File-based |
| Verified Boot | Green |
| Bootloader lock | Locked |
| SELinux | Enforcing |
| Build type | user |
| Build tags | release-keys |
| Secure ADB configuration | 1 |
| Debuggable build | 0 |
| ADB authentication property | 1 |
| Explicit ADB TCP port | No value returned |
| Wireless debugging | 0 |

These properties describe a layered security architecture: file-based encryption protects stored data; Verified Boot checks boot-chain integrity; a locked bootloader restricts unauthorised system replacement; SELinux enforces mandatory access control. Device-reported properties do not replace independent attestation.

## Application inventory

| Category | Count |
|---|---:|
| Total installed packages | 482 |
| System packages | 433 |
| Third-party packages | 49 |
| Google Play installer | 46 |
| Samsung store installer | 1 |
| Android package installer | 2 |

Installer attribution is not proof of provenance or application safety. Play Protect reported a current scan and no detected harmful applications. The owner reviewed camera, microphone, location, SMS, contacts and phone access without identifying unnecessary permissions; individual grants were not independently audited.

| Privileged access | Baseline |
|---|---|
| Active accessibility services | None; technically corroborated |
| Active device administrators | None reported in manual review |
| Notification listeners | 3 recognised applications |
| Explicit overlay allowances | 6 |
| Unknown-app installation allowance | One intentionally used alternative store |
| User-installed certificates | None reported |

Overlay and installer access were reviewed rather than treated as confirmed vulnerabilities.

## Other baseline controls

PIN and fingerprint were used; Extend Unlock was off. Find Hub and two-step verification were enabled. Password visibility, nearby device scanning and sensitive lock-screen notifications were enabled. Three additional theft protection features were disabled. Recovery email verification was outstanding. One account session remained unrecognised after identifying a legitimate TV device.

Private DNS was reported as Automatic. No explicit global proxy or custom DNS provider was returned. Always-on VPN and lockdown were manually confirmed off. Bluetooth was enabled. Null responses for password visibility and automatic backup restoration were inconclusive.

No exploitation or external exposure testing was performed.