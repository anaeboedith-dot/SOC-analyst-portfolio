# BloodHound Attack Path Mapping on lab.local

This write-up documents an assumed breach investigation of an Active Directory domain using BloodHound Community Edition. It covers both sides: how an attacker maps privilege in a domain from a single foothold, and what a defender watches for to catch that activity.

## Scenario

The starting position is assumed breach. I hold one standard, low privilege domain credential (the user sarah.whitfield) in the domain lab.local, taken as if it were phished or sprayed. No administrative access, no payload on any machine. The question an attacker asks at this point is the same question a defender fears: can this one ordinary account be walked all the way up to full domain control.

BloodHound answers that by collecting every user, group, computer, permission and trust in the domain, then drawing the shortest paths between what you control and what you want.

## Method

Collection was run from Kali with bloodhound-python against the domain controller, over normal LDAP and SMB using Sarah's credential. This is credentialed enumeration over trusted protocols, so no exploit and no code runs on any endpoint. The collected data was ingested into BloodHound CE and analysed in the graph.

1. Ingested the collected JSON (users, groups, computers, domains, GPOs, OUs, containers) into BloodHound. See screenshot 01.
2. Loaded the domain graph and confirmed the foothold account, with its group memberships, object SID and the organisational unit it sits in. See screenshot 02.
3. Mapped the full domain structure, the organisational units and the accounts inside them, to understand the terrain. See screenshots 03 and 04.
4. Marked Sarah as owned and traced her outbound rights. Every edge leaving her was a plain group membership, nothing more. See screenshot 05.
5. Followed the inheritance. A user holds every right of every group they belong to, so the groups behind Sarah became the real question. See screenshot 06.
6. Read each control edge carefully, confirming the direction of every relationship rather than trusting the layout. The edges touching the Managers group turned out to run into it, from the admin groups, not out of it. See screenshot 07.
7. Queried the groups for outbound control directly. They held none. See screenshot 08.
8. Ran the owned to Tier Zero check to settle whether any path reached domain control. See screenshot 09.

## Finding

From this single standard credential there is no attack path to Domain Admin. Sarah holds only group memberships, and the groups she belongs to hold no control over any privileged object. The admin groups control her, which is normal and expected, not the reverse.

This is a legitimate and common result. It means the account follows least privilege and the domain is not trivially escalatable from this entry point. In a real engagement the next move is not to force the graph but to change the vector: hunt for a service account that can be Kerberoasted, an account that does not require Kerberos pre-authentication, or a weak permission on an object the foothold can see.

The lesson that matters most here is reading edge direction. A control relationship only helps an attacker when it points from what they hold toward something more powerful. An edge that points the other way is the domain controlling the attacker, which is worth nothing. Misreading one arrow turns a dead end into an imagined path, so every edge was confirmed in the relationship panel before any conclusion.

## MITRE ATT&CK mapping

| Technique | ID | Where it appears here |
|-----------|----|-----------------------|
| Account Discovery: Domain Account | T1087.002 | Enumerating every domain user during collection |
| Permission Groups Discovery: Domain Groups | T1069.002 | Mapping group membership and nesting |
| Domain Trust Discovery | T1482 | Collecting domain and trust objects |
| Remote System Discovery | T1018 | Enumerating domain computers |

BloodHound and its collectors sit in the Discovery tactic. They do not exploit anything. They turn information the domain hands out freely into a map of where privilege is weak.

## What organisations look out for

This is the defender's half, and it is the reason security teams run BloodHound against their own domains before an attacker does.

**The collection is noisy even when the attack is quiet.** A BloodHound or SharpHound collection pulls the entire directory in a short burst. On the domain controller that shows up as a spike of directory service access events (Event ID 4662), a large volume of LDAP queries from a single host in a few seconds, and often a workstation or a standard user account reading objects it has no business reading. The enumeration itself is the signal.

**Logon and access events.** Credentialed collection authenticates to the domain controller, leaving logon events (4624) and, on failures during spraying that precedes it, failed logons (4625). A standard user suddenly authenticating to the DC over LDAP and SMB is worth a second look.

**Honeypot and canary objects.** Mature teams plant decoy accounts and objects that no legitimate process ever touches. Any read or query against them is a near certain sign of enumeration, because only a tool walking the whole directory would find and touch them.

**Detection tooling.** Microsoft Defender for Identity (formerly ATA) is built to flag reconnaissance like this, abnormal LDAP enumeration, account and group discovery, and lateral movement attempts, by watching domain controller traffic. A SIEM with rules for high volume LDAP queries or bulk directory reads catches the same behaviour.

**Why ACL abuse scares defenders.** The attack paths BloodHound finds are often permission relationships, not exploits. Abusing a permission to take over a group or reset a password leaves very little in ordinary logs, which is exactly why defenders map these paths in advance and remove them. You cannot alert reliably on something that looks like normal administration, so you close the path instead.

**The hardening answer.** The defensive response to a BloodHound finding is not detection alone, it is removing the path: enforce least privilege on object permissions, protect Tier Zero (the domain controllers and the accounts that own the domain) from control by lower tier accounts, clean up nested group membership, and retire the stale rights that accumulate over years. A domain where the shortest path from an owned user to Domain Admin comes back empty, as it did here, is a domain that has done this work.

## Screenshot index

| File | What it shows |
|------|---------------|
| 01 BloodHound data ingest complete | Collected domain data ingested into BloodHound CE for analysis |
| 02 Domain graph loaded from assumed-breach user | The foothold account live in the graph with its memberships and attributes |
| 03 Full domain OU structure mapped | The domain, its organisational units and the accounts within them |
| 04 Whole domain relationship web | Every modelled relationship in the domain in one view |
| 05 Sarah outbound group memberships | The foothold user's real reach, group memberships only |
| 06 Managers group membership and inherited rights | The groups behind the user, where inherited privilege would live |
| 07 Reading edge direction Administrators over Managers | Confirming a control edge runs into the group, not out of it |
| 08 Managers holds no outbound control | Query proving the groups hold no rights over any object |
| 09 Owned to Tier Zero path check | The definitive check for a full compromise route |

## Tools used

BloodHound Community Edition, bloodhound-python (collector), PostgreSQL backend, Kali Linux. Domain: lab.local, a Windows Server 2022 domain controller with two joined Windows 11 workstations, built and run as an isolated home lab for authorised practice only.
