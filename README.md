# SOC-analyst-portfolio
This portfolio contains my entire projects from offensive hacking to defensive and SOC analytics.
SOC Analyst Portfolio

Documenting my path into defensive security, built the hard way: offense first, so my defense rests on real understanding rather than theory. Every entry here is work I actually did, in my own isolated lab, with the frameworks professionals use.

Why offense first

You cannot catch what you do not understand. Before learning to defend a network, I learned how an attacker sees it, moves through it, and leaves traces behind. That attacker's lens is what this portfolio is built on, and it is what separates detection that works from detection that only looks good on paper.

Foundations completed

Core security concepts. I can frame any attack or alert through the CIA triad, confidentiality, integrity, and availability, and identify which one is under threat in seconds. I work fluently with the vocabulary that security runs on: vulnerability, threat, risk, asset, exploit, payload, attack surface, and zero day, and I can tell them apart in a live scenario rather than just define them.

The cyber kill chain. I can trace an attack across all seven stages, from reconnaissance to actions on objectives, and name the point at each stage where a defender can break the chain and stop the attack. Breaking an early link beats cleaning up a late one, and I can show exactly where those links sit.

The five phases of hacking. I can walk an intrusion through reconnaissance, scanning, gaining access, maintaining access, and covering tracks, and map each phase onto the kill chain. I understand why covering tracks targets the logs, and why defenders ship logs to a separate protected store so the evidence survives even when the local copy is wiped.

Attacker profiles. I can distinguish attacker types by motive and behavior, from script kiddies to insiders to advanced persistent threats, and explain why the profile tells a defender what to expect and what to hunt for.

Hands-on lab work

I built and ran everything in an isolated VMware lab, Kali Linux as the attacker machine, Windows as the target, sealed on an internal network so nothing leaks out.

First reconnaissance with nmap. I confirmed reachability between the two machines, then scanned my Windows target and read the results like an analyst. The firewall silently filtered 999 of the top 1000 ports, leaving one open door at port 5357. I then ran version detection and pulled the exact software behind that port, Microsoft HTTPAPI httpd 2.0, along with confirmation the host was Windows. That single detail is what an attacker uses to research known weaknesses, and seeing it from the target's side showed me precisely what a scan leaves behind for a defender to catch.

The defender's takeaway. Both scans wrote a scanning signature onto the target, many connection attempts from one source in a short window. Because I ran the attack myself, I know exactly what that pattern looks like in the logs, which is the first thing I will learn to alert on.

Bridging to defense

I can explain how an attack unfolds end to end and name a detection opportunity at each step. I work with MITRE ATT&CK as the map of real attacker behavior, and I can place a technique like active scanning under its tactic and find the detection guidance that goes with it. The nmap work I did maps cleanly to the reconnaissance tactic and the active scanning technique, which is the kind of translation a SOC analyst does every day.

Strengths I bring

I reason through full attack scenarios and connect the stages without prompting. I am comfortable at the keyboard in a real lab, reading live tool output rather than following steps blindly. I retain and build on what I learn across sessions, and I approach every system through both the attacker's intent and the defender's response at once.

What I am moving to next

Deeper offensive operations in the lab: footprinting and open source intelligence, full scanning and enumeration, vulnerability analysis, hands-on exploitation against my Windows target, and post exploitation, carried through to retrieving data from a target I am authorized to test. Once I can run a complete attack myself, I turn the lens around and move into SOC and blue team work: logging with Sysmon, reading Windows and Linux logs, standing up a SIEM, and writing detections aimed first at the exact techniques I learned to run.
