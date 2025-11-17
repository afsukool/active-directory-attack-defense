# AD Attack and Defense Notes

## Phase 1: Enumeration
- Used SharpHound to collect AD data.
- Ran BloodHound to map privilege escalation paths.

## Phase 2: Attacks
### Kerberoasting
impacket-GetUserSPNs -dc-ip <DC-IP> domain.local/user:password -request

### AS-REP Roasting

### Privilege Escalation
- Identified writable ACL on domain group.
- Modified group membership to escalate privileges.

## Phase 3: Defense
- Applied LAPS for automatic local admin password rotation.
- Enforced GPO restriction on local admin accounts.
- Implemented firewall rules to reduce attack surface.

## Final Notes
This lab provided practical exposure to real-world AD attack chains and defensive strategies.
