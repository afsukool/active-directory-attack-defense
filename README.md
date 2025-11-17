# Active Directory Attack and Defense Lab

Hands-on Active Directory lab demonstrating enumeration, privilege escalation, and defensive hardening.

## Lab Setup
- Domain Controller: Windows Server 2019
- Workstation: Windows 10
- Attacker Machine: Kali Linux

## Objectives
- Enumerate AD users, groups, ACLs and privileges.
- Perform Kerberoasting and AS-REP Roasting.
- Identify lateral movement techniques.
- Apply defenses: LAPS, GPO hardening, password policies.

## Tools Used
- BloodHound + SharpHound
- PowerView
- CrackMapExec
- Impacket scripts
- Mimikatz

## Attack Techniques Demonstrated
- Kerberoasting
- Pass-the-Hash
- Enumerating domain objects
- Privilege escalation via misconfigurations
- Extracting credentials from LSASS

## Defensive Measures Implemented
- LAPS deployment
- Disable SMBv1
- GPO hardening
- Enforce strong password policy

## Files
- `attack-defense-notes.md`
- `lab-diagram.png`
