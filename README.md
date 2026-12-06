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
I built an isolated VMware lab, Kali Linux as the attacker machine and Windows as the target, sealed so nothing leaks out. I confirmed reachability between the two machines, then scanned my Windows target and read the results like an analyst. The firewall silently filtered 999 of the top 1000 ports, leaving one open door at port 5357. I ran version detection and pulled the exact software behind that port, Microsoft HTTPAPI httpd 2.0, along with confirmation the host was Windows. That single detail is what an attacker uses to research known weaknesses, and seeing it from the target's side showed me what a scan leaves behind for a defender to catch.

### Bridging to defense
I can explain how an attack unfolds end to end and name a detection opportunity at each step. I work with MITRE ATT&CK as the map of real attacker behavior, and I can place a technique like active scanning under its tactic and find the detection guidance that goes with it. My nmap work maps cleanly to the reconnaissance tactic and the active scanning technique, which is the kind of translation a SOC analyst does every day.

## Week 2: Offensive operations

### Reconnaissance and footprinting
I can run the information-gathering phase that opens every real attack. I know the difference between passive recon, reading public sources through OSINT without ever touching the target, and active recon, which queries the target directly and can be noticed. I know the three categories of information footprinting collects, network, system, and organizational, and why a single job advert can be dangerous: it leaks staff emails and the exact software a company runs, handing an attacker both a phishing list and a list of technologies to find weaknesses in.

### Scanning
I understand scanning from the packet up. I can explain the TCP three-way handshake, SYN, SYN-ACK, ACK, and read the port states that every scan sorts targets into: open, closed, and filtered. I know the main scan types and their flags and when to use each: the half-open SYN scan with -sS, the full connect scan with -sT, UDP scanning with -sU, host discovery with -sn, forcing a scan on a ping-blocking host with -Pn, service and version detection with -sV, OS detection with -O, the aggressive all-in-one with -A, port selection with -p, -p- and -F, and timing with -T4.

I ran this live in my lab. I performed host discovery across the whole network range with a ping sweep, separated the real target from the virtual network infrastructure by its MAC address, then ran a full SYN, version, and OS scan. It revealed the Windows file-sharing trio, ports 135, 139, and 445, with SMB on port 445 as the key attack surface on an older Windows build, exactly the kind of exposed, outdated service an attacker hunts for. I also worked with Zenmap, the graphical version of nmap, so I can read results in both the terminal and a table view.

### How I read a scan
I read results the way an attacker does: open ports first, then the service and version on each, then the high-value services like SMB, remote desktop, and SSH, then the operating system, and finally anything outdated, because old software has ready-made exploits. I also learned to distrust a result that looks too good to be true: a scan reporting hundreds of random open ports is almost never real, and a believable result is a short, honest list.

### Scope discipline
Every scan I run is against a machine I own or am explicitly authorized to test, never a real or third-party system. I verify the target address before every scan and keep my lab sealed on a host-only network, because the line between a legal exercise and an illegal one can be a single mistyped digit.

## Strengths I bring

I reason through full attack scenarios and connect the stages without prompting. I am comfortable at the keyboard in a real lab, reading live tool output rather than following steps blindly. I retain and build on what I learn across sessions, and I approach every system through both the attacker's intent and the defender's response at once.

## What I am moving to next

Enumeration, digging into the exposed SMB service on port 445 to pull users, shares, and the detail that sets up a break-in. From there: vulnerability analysis, turning findings into a confirmed way in, then hands-on exploitation against my Windows target and post exploitation, carried through to retrieving data from a target I am authorized to test. Once I can run a complete attack myself, I turn the lens around into SOC and blue team work: logging with Sysmon, reading Windows and Linux logs, standing up a SIEM, and writing detections aimed first at the exact techniques I learned to run.

## Enumeration
Offensive Module 3, Enumeration, completed. 

Enumeration actively connects to open services to extract specific detail, the step beyond scanning. I enumerated SMB on port 445 using nmap SMB scripts and enum4linux. I pulled the exact OS, Windows 8.1 build 9600, the computer name WIN-1L9A5R94N4F, and the workgroup, and confirmed hidden administrative shares exist. The target refused a null session, an anonymous no-credential connection, which blocked deeper anonymous enumeration. 

I learned this is a realistic, well-secured response, and that a blocked approach is information, not failure: with anonymous access closed, the attacker pivots to asking whether the service itself has an exploitable flaw. 

I also learned the nmap syntax rule that a flag's list is comma-separated with no spaces, while command pieces are space-separated.

Enumeration, deepened with a populated lab. I built realistic assets on both VMs: local users and groups, and shares with different permissions on Windows, and SSH, FTP, web, and Samba services plus a user and share on Kali. I then ran credentialed SMB enumeration from Kali against Windows using smbclient with a valid login, listed the shares, connected into the restricted Finance share, downloaded a confidential file, and read it on Kali. This is the full access-to-exfiltration chain. Key lessons: Linux is case-sensitive so -L and -U must be capitals, each OS has its own commands so Windows net user runs only on Windows, IP addresses change via DHCP so host discovery comes first every time, and a single valid credential is enough to turn a denied enumeration into full share access.
