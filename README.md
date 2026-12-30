# SOC Analyst Portfolio

Hands-on security work carried out in an isolated home lab, documented as I go. The through-line is simple: learn to attack a system properly, then turn around and read that same attack from the defender's side. Everything here is run against purpose-built or intentionally vulnerable machines on a host-only network, with no connection to the internet or any real system.

The goal is a SOC analyst role, backed by the ability to recognize an attack in the logs because I have run it myself.

## The lab

- Attacker: Kali Linux
- Targets: a Windows 8.1 workstation, a Metasploitable 2 Linux host, and a Windows domain (lab.local) with a Windows Server 2022 domain controller and two Windows 11 workstations joined to it
- Network: host-only, isolated, three machines reachable to each other and nothing else
- Platform: VMware Workstation

## Progress

### Week 1: Foundations

Core security concepts (the CIA triad, attacker profiles), the cyber kill chain, and the five phases of hacking. Built the lab, ran the first nmap scans between the Kali attacker and a Windows target, and mapped the phases onto MITRE ATT&CK as the bridge to defense.

### Week 2: Reconnaissance and scanning

Footprinting and reconnaissance, scan types and the TCP handshake, nmap flags and Zenmap, and reading scan results to tell a live host and an open service apart. Set the working rule that holds across everything here: only test systems I own or am authorized to test.

### Week 3: Enumeration, vulnerability analysis, and exploitation

SMB enumeration on port 445, credentialed share access with smbclient, and vulnerability analysis of MS17-010 (EternalBlue) on the Windows 8.1 target. Exploited it with Metasploit to a Meterpreter session running as `NT AUTHORITY\SYSTEM`, then dumped credential hashes and exfiltrated a file. Walked covering tracks as the final offensive phase.

### Lab expansion

Populated both machines with realistic assets (local users, groups, department shares with real files, running services) so enumeration returns something worth reading. Added Metasploitable 2 as a second target type, giving a connected three-machine lab. Installed and organized a full offensive toolkit on Kali (netexec, enum4linux-ng, impacket, evil-winrm, nikto, gobuster, smbmap, alongside the built-in nmap, Metasploit, searchsploit, hydra, hashcat, and john) and stood up Greenbone / OpenVAS for authenticated vulnerability scanning.

### Metasploitable 2 attacks

Worked each exposed service as a full kill chain: break in, hold access, take data, cover tracks, and write it up. The vsFTPd 2.3.4 backdoor to a Meterpreter session is one example in the featured walkthrough.

### Active Directory

Built a Windows Server 2022 domain controller and promoted it to a new forest, lab.local, then built a realistic mini organization on it: departmental OUs, security groups, eleven user accounts, department file shares locked down with layered share and NTFS permissions, and a Group Policy login banner enforced across two domain-joined Windows 11 workstations. Confirmed segmentation by checking that a Finance user is correctly denied the HR share. The full build is documented in its own repository: [active-directory-lab](https://github.com/anaeboedith-dot/active-directory-lab).

### Active Directory attack and detection

Attacked the domain from Kali, starting with a foothold as a standard user. The privilege-escalation attempt was blocked: Microsoft Defender quarantined each payload, and Tamper Protection refused every attempt to switch Defender off, including a registry edit made in Safe Mode. That failure is the lesson, so I read it from the other side.

### The defender's view

Read the same attack back from the workstation's own logs in Event Viewer. The Defender operational log showed the payloads detected and quarantined (events 1116 and 1117). The PowerShell operational log captured the attacker's obfuscated command in plain text (event 4104). The Security log tied a standard user logon (4624) to the processes it then spawned (4688). Mapping each attacker action to the events it leaves behind is the core SOC skill this portfolio is built around.

## Tools

Kali Linux, nmap, Zenmap, Metasploit, smbclient, enum4linux-ng, netexec, impacket, evil-winrm, Greenbone / OpenVAS, Windows Server 2022, Windows Event Viewer, VMware Workstation.

## Featured walkthrough

See the full attack-and-detect walkthrough: [Attack-and-Detect](Attack-and-Detect/)

A complete attack chain run end to end, then read back from the Windows logs. It covers scanning, enumeration, exploitation to SYSTEM, a second target, a domain foothold where privilege escalation was blocked, and the Defender, Security, and PowerShell events each step generated. This is the clearest single picture of what the work has built toward.

## Next

Rebuild a standalone target and run the full attack again for speed and repetition
See the full host-compromise walkthrough: [Full-Host-Compromise](Full-Host-Compromise/), 
 
Then move into the defensive track in depth: Sysmon, Splunk, structured log analysis, a SIEM, writing detections for the attacks above, and running an incident end to end.
See the BloodHound attack-path mapping walkthrough: [BloodHound-Attack-Path-Mapping](BloodHound-Attack-Path-Mapping/)
