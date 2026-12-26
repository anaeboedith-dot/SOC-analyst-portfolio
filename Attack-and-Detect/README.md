# Attack and Detect: A Full Lab Walkthrough

This is a complete attack chain run end to end in an isolated lab, followed by the same attack read back from the defender's side. The point is to show both halves of the work: how an intrusion is carried out, and what it leaves behind in the logs for a SOC analyst to find.

The lab is a host-only network with no connection to the internet or any real system. All targets are either purpose-built or intentionally vulnerable machines used for authorized practice.

## The lab

- Attacker: Kali Linux (192.168.88.129)
- Targets: a Windows 8.1 workstation, a Metasploitable 2 Linux host, and a Windows domain (lab.local) with a Windows Server 2022 domain controller and Windows 11 workstations joined to it
- Tools: nmap, Metasploit, smbclient, and native Windows Event Viewer for the defensive analysis

## Part 1: The attack

### 1. Reconnaissance and scanning

The first step is finding what is on the network and what each host is running. An nmap service and OS scan returns the open ports, the service behind each one, and a best guess at the operating system.

![Network scan with nmap showing open ports 135, 139 and 445 and a Windows OS fingerprint](<images/01 Network scan - nmap ports and OS detection.png>)

Ports 135, 139 and 445 are open, which points to Windows file sharing (SMB). That is the thread to pull on next.

### 2. Enumeration

With a target and a service identified, the next step is to list what SMB exposes. Using a valid low-privilege account, smbclient lists the shared folders on the host, including a department share named Finance.

![SMB share enumeration with smbclient listing ADMIN$, C$, Finance, IPC$ and Public shares](<images/02 SMB enumeration - share listing with credentials.png>)

### 3. Vulnerability analysis and exploitation

The Windows 8.1 target runs an unpatched version of SMBv1 and is vulnerable to MS17-010 (EternalBlue). Metasploit confirms the vulnerability, then exploits it. The result is a Meterpreter session running as NT AUTHORITY\SYSTEM, the highest privilege level on the machine. The full chain, vulnerable to session to SYSTEM, is visible in one window.

![EternalBlue exploitation confirming the target is vulnerable and opening a Meterpreter session as NT AUTHORITY SYSTEM](<images/03 Exploitation - EternalBlue to SYSTEM on Windows 8.png>)

### 4. A second target: Metasploitable 2

The same method applies to a different target and a different weakness. Metasploitable 2 runs vsFTPd 2.3.4, a version shipped with a backdoor. Metasploit triggers it and opens a session, showing that the approach is not tied to a single exploit.

![Metasploitable exploitation using the vsFTPd 2.3.4 backdoor to open a Meterpreter session](<images/04 Exploitation - Metasploitable vsftpd backdoor.png>)

### 5. The domain: foothold and privilege escalation

Against the Windows domain, the attack starts from a foothold as a standard user, Sarah. The goal from there is to climb to full control. This is where a hardened target pushes back: the getsystem privilege-escalation attempt fails against every method it tries, because the workstation's defenses hold.

![Meterpreter session running as standard user LAB Sarah with the getsystem privilege escalation attempt failing](<images/05 Foothold as standard user - privilege escalation blocked.png>)

A foothold is not a full breach. The gap between getting in as a low-privilege user and taking full control is exactly where a defender has the best chance to catch the attack. The rest of this walkthrough reads that gap from the logs.

## Part 2: The defender's view

A defender rarely watches an attack happen live. They read what it left behind. Every action above leaves a trace in the Windows logs on the target. These are read in Event Viewer on the workstation.

### 6. Microsoft Defender caught the payloads

The Defender operational log records every detection. Event ID 1116 is a threat detected, and 1117 is the action taken, usually quarantine. Each privilege-escalation payload that was dropped shows up here as a detect-and-quarantine pair, timestamped, on WS01.

![Windows Defender operational log showing event 1116 threat detected and 1117 action taken](<images/06 Defender log - threat detected and quarantined.png>)

### 7. PowerShell recorded the attacker's own command

Script block logging (event ID 4104) captures the exact PowerShell that ran. Here it is an obfuscated, base64-encoded, compressed payload, run under Sarah's account. The attacker's own command, in plain text, in the defender's log.

![PowerShell operational log event 4104 showing an obfuscated encoded command run as Sarah](<images/07 PowerShell log - attacker command captured 4104.png>)

### 8. The Security log tied it to an account

The Security log records logons (event 4624) and process creation (event 4688). Read together, they show a standard user account logging on and then spawning processes it would not normally run. That pattern, a low-privilege account behaving like an attacker, is the signal a SOC analyst acts on.

![Windows Security log showing logon event 4624 and process creation 4688 events](<images/08 Security log - logon and process creation events.png>)

### 9. What held the line

The reason the escalation failed is here. An attempt to disable Defender by editing the TamperProtection value in the registry is refused, even after booting the machine into Safe Mode. Tamper Protection kept the defense switched on, so the controls that caught the payloads could not be turned off from inside the session.

![Registry Editor refusing to edit the TamperProtection value, with the machine in Safe Mode](<images/09 Tamper Protection - registry disable of Defender refused.png>)

## Event IDs that tell the story

| Event ID | Log | What it records | Why it matters |
|---|---|---|---|
| 1116 | Defender | Threat detected | Defender saw a malicious payload |
| 1117 | Defender | Action taken | The payload was quarantined |
| 4624 | Security | Successful logon | Confirms the foothold and the account used |
| 4688 | Security | Process creation | Shows a standard user spawning attacker tooling |
| 4104 | PowerShell | Script block executed | Captures the attacker's exact command |

## What this demonstrates

- A full offensive chain carried out in a controlled lab: scanning, enumeration, vulnerability analysis, exploitation, and post-exploitation, against three different target types.
- The defensive reading of that same chain from Windows logs, mapping each attacker action to the events it generates.
- An understanding of why the domain attack was contained: endpoint controls that log, detect, and resist being disabled are what separate a foothold from a full compromise.

The ability to run the attack and then explain what it looks like to the defender is the core of the SOC analyst role.
