# Windows Server RDS Learning Path 51 — Restrict Direct RDP to the Session Host

**Level:** Advanced · **Module:** 51/70

## Goal
Require external users to traverse RD Gateway and limit direct RDP to approved internal management paths.

## Setup
1. Record current Session Host RDP firewall rules and perimeter mappings.
2. Identify Gateway and approved admin source addresses.
3. Scope the Session Host Remote Desktop firewall rules to those sources.
4. Remove any external/NAT exposure of TCP/UDP 3389.
5. Test direct RDP from EXTCL01 and confirm it is unavailable.
6. Test Gateway access and internal admin access.
7. Preserve rollback and console access.

```powershell
Get-NetFirewallRule -DisplayGroup 'Remote Desktop' |
 Get-NetFirewallAddressFilter
Test-NetConnection RDS01 -Port 3389
Test-NetConnection <gateway-fqdn> -Port 443
```

## Evidence
Store before/after rule scope, external direct-RDP denial, Gateway success, internal admin success and rollback details under `evidence/`.

## Troubleshooting
If Gateway traffic fails after scoping, confirm the actual source address seen by RDS01 and validate the approved management path.

## Security
Session Hosts should not be Internet-facing. Gateway provides the controlled HTTPS entry point.

## Rollback
Restore the exported firewall policy from console access if required.

## Next
`Windows-Server-RDS-Learning-Path-52-Configure-MFA-Architecture-for-RD-Gateway`
