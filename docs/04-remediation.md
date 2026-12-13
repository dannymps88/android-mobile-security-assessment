# Remediation and change log

All changes were manually applied by the device owner; no automated configuration changes or destructive tests were performed.

| Change ID | Control | Before | After | Evidence |
|---|---|---|---|---|
| CHG-001 | Password visibility | On | Off | Owner confirmation |
| CHG-002 | Theft Detection Lock | Off | On | Owner confirmation |
| CHG-003 | Offline Device Lock | Off | On | Owner confirmation |
| CHG-004 | Remote Lock | Off | On | Owner confirmation |
| CHG-005 | Unrecognised account session | Active | Signed out | Owner confirmation |
| CHG-006 | Recovery email | Unverified | Verified | Owner confirmation |
| CHG-007 | Sensitive lock-screen content | Allowed | Hidden | ADB: 1 to 0 |
| CHG-008 | Nearby device scanning | On | Off | Owner confirmation |
| CHG-009 | Always-on VPN | Off | On | ADB: configured VPN package |
| CHG-010 | Block connections without VPN | Off | On | ADB: null baseline to 1; manual baseline confirmed off |

## Decisions and trade-offs
The six overlay allowances were retained because the owner uses the applications. This does not prove each permission is necessary. Alternative-store installation access was retained for intentional use. No change was made to Bluetooth or Private DNS.

VPN lockdown can affect network-dependent services, local network access or captive portals. If connectivity problems occur, review the VPN configuration and any changes deliberately rather than disabling protections indiscriminately.

## Diagnostic cleanup
The owner was instructed to revoke USB debugging authorisations, disable USB debugging and switch off Developer options. ADB initially still reported an authorised device, then offline. After reconnection and restarting the ADB server, the device list was empty. The empty list confirms no active connection; it does not alone prove that every Developer options setting is off. Wireless debugging returned 0 at the last technical configuration check.

## Validation status
Ten changes were recorded. Seven relied on owner confirmation; three were corroborated by configuration queries. Functional anti-theft and VPN failover testing and confirmation of routine application operation remain outstanding.