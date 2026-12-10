# SOC Analyst Portfolio

Documenting my path into defensive security, built the hard way: offense first, so my defense rests on real understanding rather than theory. This portfolio runs from offensive hacking through to defensive and SOC work, and every entry is work I actually did, in my own isolated lab, with the frameworks professionals use.

## Why offense first

You cannot catch what you do not understand. Before learning to defend a network, I learned how an attacker sees it, moves through it, and leaves traces behind. That attacker's lens is what this portfolio is built on, and it is what separates detection that works from detection that only looks good on paper.

## Week 1: Security foundations

### Core security concepts
I can frame any attack or alert through the CIA triad, confidentiality, integrity, and availability, and identify which one is under threat in seconds. I work fluently with the vocabulary that security runs on: vulnerability, threat, risk, asset, exploit, payload, attack surface, and zero day, and I can tell them apart in a live scenario rather than just define them.

### The cyber kill chain
I can trace an attack across all seven stages, from reconnaissance to actions on objectives, and name the point at each stage where a defender can break the chain and stop the attack. Breaking an early link beats cleaning up a late one, and I can show exactly where those links sit.

### The five phases of hacking
I can walk an intrusion through reconnaissance, scanning, gaining access, maintaining access, and covering tracks, and map each phase onto the kill chain. I understand why covering tracks targets the logs, and why defenders ship logs to a separate protected store so the evidence survives even when the local copy is wiped.

### Attacker profiles
I can distinguish attacker types by motive and behavior, from script kiddies to insiders to advanced persistent threats, and explain why the profile tells a defender what to expect and what to hunt for.

### First reconnaissance with nmap
I built an isolated VMware lab, Kali Linux as the attacker machine and Windows as the target, sealed so nothing leaks out. I confirmed reachability between the two machines, then scanned my Windows target and read the results like an analyst. I ran version detection to pull the exact software behind an open port, which is what an attacker uses to research known weaknesses, and seeing it from the target's side showed me what a scan leaves behind for a defender to catch.

### Bridging to defense
I can explain how an attack unfolds end to end and name a detection opportunity at each step. I work with MITRE ATT&CK as the map of real attacker behavior, and I can place a technique like active scanning under its tactic and find the detection guidance that goes with it.

## Week 2: Offensive operations

### Reconnaissance and footprinting
I can run the information-gathering phase that opens every real attack. I know the difference between passive recon, reading public sources through OSINT without ever touching the target, and active recon, which queries the target directly and can be noticed. I know the three categories of information footprinting collects, network, system, and organizational, and why a single job advert can be dangerous: it leaks staff emails and the exact software a company runs, handing an attacker both a phishing list and a list of technologies to find weaknesses in.

### Scanning
I understand scanning from the packet up. I can explain the TCP three-way handshake, SYN, SYN-ACK, ACK, and read the port states every scan sorts targets into: open, closed, and filtered. I know the main scan types and flags and when to use each: the half-open SYN scan with -sS, the connect scan with -sT, UDP with -sU, host discovery with -sn, forcing a scan on a ping-blocking host with -Pn, service and version detection with -sV, OS detection with -O, the aggressive all-in-one with -A, port selection with -p, -p- and -F, and timing with -T4. Live in my lab I ran host discovery, identified the real target by its MAC address, and ran a full SYN, version, and OS scan that exposed the Windows file-sharing trio, ports 135, 139, and 445, with SMB on 445 as the key attack surface on an older Windows build.

### How I read a scan
I read results the way an attacker does: open ports first, then the service and version on each, then high-value services like SMB, remote desktop, and SSH, then the operating system, and finally anything outdated, because old software has ready-made exploits. I also learned to distrust a result that looks too good to be true: a scan reporting hundreds of random open ports is almost never real.

### Scope discipline
Every scan I run is against a machine I own or am explicitly authorized to test, never a real or third-party system. I verify the target address before every scan and keep my lab sealed on a host-only network, because the line between a legal exercise and an illegal one can be a single mistyped digit.

## Week 3: Breaking in, from enumeration to full control

### Enumeration
I enumerated SMB on port 445 with nmap SMB scripts and enum4linux, pulling the exact OS (Windows 8.1 build 9600), the computer name, the workgroup, and confirmation that hidden administrative shares existed. The target refused anonymous null-session access, a well-secured response, so I pivoted. I then built a realistic lab, with users, groups, and shares of differing permissions on Windows and SSH, FTP, web, and Samba services on Kali, and ran credentialed SMB enumeration from both sides: from Kali I listed the shares with a valid login, connected into a restricted share, and exfiltrated a confidential file, and from Windows I enumerated Kali's services and pulled its exact Samba version. The lesson underneath it all: a single valid credential turns a denied enumeration into full access.

### Vulnerability analysis
I can judge whether a weakness actually matters to an attacker, not just that it exists. I weigh four things: the impact, where remote code execution is the top prize because it means running my own code on the target; whether it needs a login, since an unauthenticated flaw is far more dangerous; whether it is reachable over the network; and whether a ready-made exploit exists. I ran nmap's MS17-010 script against my target and confirmed it VULNERABLE to EternalBlue, CVE-2017-0143, a high-risk unauthenticated remote code execution flaw in SMBv1, the same weakness behind the WannaCry outbreak. It scored on all four counts, which marked it as the way in.

### Gaining access
I used Metasploit to turn that confirmed weakness into a real break-in. I loaded the EternalBlue exploit module, set the target and my own callback address, and learned the subtle naming rules of the framework. When the first attempt did not land a session, I tuned it with valid SMB credentials to make it reliable, exactly the kind of adjustment real exploitation takes, and landed a Meterpreter session on the target.

### Post-exploitation
Inside the machine, getuid confirmed I was running as NT AUTHORITY SYSTEM, the most powerful account on Windows, so no privilege escalation was even needed. I read the system from the inside, dumped every account's password hash with hashdump, and recognized that several accounts, including the Administrator, carried the well-known empty-password hash, meaning they had no password at all. I then browsed the file system and downloaded a confidential file from the target to my own machine. That is the full chain: recon, scan, enumerate, confirm the flaw, exploit, rise to SYSTEM, steal credentials and data.

### The defender's view
Every step of that intrusion left a trail: the exploit traffic over SMB, a new SYSTEM-level process, the password database being read, and a file leaving the machine. Because I ran the attack myself, I know exactly what this sequence looks like in the logs, which is the precise telemetry I will build detections for on the defensive side.

## Strengths I bring

I reason through full attack scenarios and connect the stages without prompting. I am comfortable at the keyboard in a real lab, reading live tool output rather than following steps blindly, and I can tune an attack when the first attempt does not work. I retain and build on what I learn across sessions, and I approach every system through both the attacker's intent and the defender's response at once.

## What I am moving to next

Finishing the offensive track with covering tracks, how attackers try to hide what they did, then a full end-to-end attack challenge on a fresh target that I run from scratch. After that I turn the lens around into SOC and blue team work: logging with Sysmon, reading Windows and Linux logs, alert triage with MITRE ATT&CK, standing up a SIEM, and writing detections aimed first at the exact techniques I now know how to run.
