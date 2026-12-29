# Full Host Compromise: One Machine, End to End

This entry follows a single attacker through a complete intrusion on one standalone Windows 8.1 host, then reads each step back from the defender's side in the machine's own Windows event logs. It picks up from the password-spray entry, where the account jdoe was cracked. Here that stolen account is put to work, a second way in is found, control is deepened, and the attacker tries to erase the evidence.

The lab is a host-only, isolated network. The attacker is Kali Linux at 192.168.88.129. The target is a workgroup Windows 8.1 box, WIN-50FOA33U2QP. Detection is done with built-in Windows auditing, read in Event Viewer.

## 1. Stolen account, stolen data

The password spray gave up the account jdoe. The first thing a real attacker does with a working login is find what it can reach. Here jdoe is used to connect to the Finance share and pull the salaries file straight down to Kali.

![smbclient session as jdoe listing the Finance share and downloading the salaries file](<images/01 Data theft - looting the Finance share as jdoe.png>)

MITRE T1078, Valid Accounts, leading to T1039, Data from Network Shared Drive.

## 2. The defender sees the access

Because object-access auditing is on, the box records the file activity. Event 5145, Detailed File Share, ties the account jdoe to a file-share object being accessed over the network. This is how a defender proves which account touched the data, not just that a share was browsed.

![Windows Event 5145 showing jdoe accessing a file share object on WIN-50FOA33U2QP](<images/02 Detection - Event 5145 file share access by jdoe.png>)

## 3. A second way in, with no password at all

A stolen login is one route. Exploiting a flaw is another. The host runs an unpatched SMBv1 and is vulnerable to MS17-010, EternalBlue. Metasploit exploits it and returns a Meterpreter shell running as NT AUTHORITY\SYSTEM, the highest privilege on the machine, with no credentials used.

![EternalBlue exploitation returning a Meterpreter shell as NT AUTHORITY SYSTEM with sysinfo confirming the target](<images/03 Exploitation - EternalBlue to SYSTEM shell.png>)

MITRE T1210, Exploitation of Remote Services.

## 4. Digging in and stealing the keys

With SYSTEM access, the attacker makes sure they can return and takes everything worth taking. A hidden admin account is planted so the attacker can log back in without re-exploiting, and every local password hash is dumped for cracking or reuse elsewhere.

![Meterpreter shell creating a backdoor admin account and running hashdump to extract all local password hashes](<images/04 Persistence and credential theft - backdoor admin and hashdump.png>)

MITRE T1136.001, Create Account, and T1098, Account Manipulation, for the backdoor, and T1003, OS Credential Dumping, for the hashes.

## 5. Trying to erase the evidence

Last, the attacker clears the logs to hide the whole operation, wiping the Application, System, and Security logs from the Meterpreter session.

![Meterpreter clearev wiping records from the Application, System and Security logs](<images/05 Covering tracks - wiping the event logs from Kali.png>)

MITRE T1070.001, Clear Windows Event Logs.

## 6. The wipe is the loudest signal of all

Here is the lesson of the whole night. The exploitation itself was nearly silent in native logs, which is exactly why real defenders need deeper telemetry. But clearing the logs is not stealth, it is a flare. After the wipe, the Security log holds a single entry: Event 1102, the log was cleared. The attacker destroyed the detail but created the one event that tells a SOC analyst, beyond doubt, that a high-privilege compromise happened and someone wanted it hidden.

![Windows Security log reduced to a single Event 1102 recording that the log was cleared](<images/06 Detection - Event 1102 the log wipe red flag.png>)

## The attack chain at a glance

| Stage | Action | MITRE |
|---|---|---|
| Access | Stolen account jdoe reused | T1078 |
| Collection | Looted the Finance share | T1039 |
| Exploitation | EternalBlue to SYSTEM | T1210 |
| Persistence | Backdoor admin account | T1136.001, T1098 |
| Credential theft | Dumped local password hashes | T1003 |
| Defense evasion | Cleared the event logs | T1070.001 |

## What this demonstrates

- A full intrusion lifecycle on one host: reusing stolen access, data theft, remote exploitation to SYSTEM, persistence, credential dumping, and anti-forensics.
- The defender's reading of each step from native Windows auditing, including the account behind a file access and the single event that survives a log wipe.
- The practical limit of host logs: exploitation can be quiet, so the strongest answer is to forward logs off the box in real time, where an attacker who owns the machine still cannot erase them. That is the bridge to a SIEM.
