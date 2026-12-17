# VA Lab: Enumeration Challenges

**Name:** Sara Ayra Binti Sh Ahmad Zakie  
**Subject:** IKB21403 Vulnerability Analysis, Chapter 5

## Lab setup

| Machine | Role | IP address |
|---|---|---|
| Kali Linux 2026.3 | Attacker | 192.168.56.107 |
| Metasploitable 2 | Victim | 192.168.56.108 |

VirtualBox 7.2.4, Host-only network (no internet). The Kali clock is set to UTC-5, so screenshot times are 13 hours behind Malaysia time.

For Challenge 21 only, Samba AD and windapsearch were installed (Kali was on NAT for the downloads, then returned to Host-only) and Kali acted as the domain controller for `domain.local`.

## Summary

| # | Challenge | Status |
|---|---|---|
| 1 | NetBIOS Enumeration | Completed |
| 2 | Fast Nmap Scan | Completed |
| 3 | DNS Records | Completed |
| 4 | SNMPwalk | Limitation |
| 5 | TTL OS Fingerprinting | Completed |
| 6 | Anonymous LDAP Query | Limitation |
| 7 | SMTP VRFY / EXPN | Completed |
| 8 | NTP Enumeration | Limitation |
| 9 | FTP Banner | Completed |
| 10 | Anonymous FTP Login | Completed |
| 11 | SMB NSE Enumeration | Completed |
| 12 | Enum4linux | Completed |
| 13 | NFS Exports | Completed |
| 14 | SNMP NSE | Limitation |
| 15 | DNS Zone Transfer | Limitation |
| 16 | Version Detection | Completed |
| 17 | OS Detection | Completed |
| 18 | Finger Enumeration | Limitation |
| 19 | RPC Info | Completed |
| 20 | DNSSEC Enumeration | Limitation |
| 21 | Windapsearch LDAP | Completed |
| 22 | Correlation Table | Completed |
| 23 | DNS Cache Snooping | Completed |
| 24 | Wireshark OS Detection | Completed |
| 25 | IKE Scan | Limitation |
| 26 | Full Enumeration Profile | Completed |
| 27 | IPv6 Discovery | Completed |
| 28 | NTP Trace | Limitation |
| 29 | SMTP Enumeration via Nmap | Completed |
| 30 | Final CTF Enumeration | Limitation |

"Limitation" means the command was run but the service or tool was not available, or the server refused.

## Challenge 1: NetBIOS Enumeration

**Status:** Completed

**Command:**

```bash
nmblookup -A 192.168.56.108
```

**Findings:** Name `METASPLOITABLE` registered with suffixes `<00>`, `<03>`, `<20>`; group `WORKGROUP` with `<00>`, `<1e>`.

**Evidence:**

![Challenge 1 evidence](evidence/c01.png)

**Analysis:** `<00>` unique is the hostname, `<00>` group is the workgroup, `<03>` is the messenger service, `<20>` shows that file sharing (SMB) is on, and `<1e>` relates to browser elections.

**Limitations:** `nbtstat -a` is a Windows command, so the Linux equivalent `nmblookup -A` was used. The MAC field shows all zeros in this reply; the real MAC appears in the Nmap scans.

---

## Challenge 2: Fast Nmap Scan

**Status:** Completed

**Command:**

```bash
nmap -n -F 192.168.56.108
```

**Findings:** 18 open TCP ports: 21, 22, 23, 25, 53, 80, 111, 139, 445, 513, 514, 2049, 2121, 3306, 5432, 5900, 6000, 8009.

**Evidence:**

![Challenge 2 evidence](evidence/c02.png)

**Analysis:** A large number of services are exposed, including cleartext ones (FTP, Telnet, rlogin, rsh).

**Limitations:** `-F` checks only the 100 most common ports; the full version scan (Challenge 16) found more. A first attempt without `-n` did not finish and was cancelled.

---

## Challenge 3: DNS Records

**Status:** Completed

**Command:**

```bash
nslookup google.com
nslookup -type=MX google.com
nslookup -type=NS google.com
```

**Findings:** A: `142.251.223.46`. AAAA: four addresses (`2404:6800:4001:c01::66`, `::71`, `::65`, `::8b`). MX: `10 smtp.google.com`. NS: `ns1` to `ns4.google.com`.

**Evidence:**

![Challenge 3 evidence](evidence/c03.png)

**Analysis:** A and AAAA records give the IPv4 and IPv6 addresses, MX names the mail server, and NS lists the name servers (four, for redundancy). The answers are non-authoritative because they came from the local resolver, not from Google's own name servers.

**Limitations:** Run from the Windows host because the lab VMs have no internet. `dig ANY` was not run since `dig` is a Linux tool. Addresses can differ by location and time.

---

## Challenge 4: SNMPwalk

**Status:** Limitation

**Command:**

```bash
snmpwalk -v1 -c public 192.168.56.108
```

**Findings:** `Timeout: No Response`.

**Evidence:**

![Challenge 4 evidence](evidence/c04.png)

**Analysis:** No SNMP information was leaked. A follow-up UDP scan (Challenge 14) shows port 161 is closed.

**Limitations:** The target does not run an SNMP service.

---

## Challenge 5: TTL OS Fingerprinting

**Status:** Completed

**Command:**

```bash
ping -c 4 192.168.56.108
```

**Findings:** 4 of 4 replies, `ttl=64`.

**Evidence:**

![Challenge 5 evidence](evidence/c05.png)

**Analysis:** TTL 64 suggests Linux or Unix (Windows usually starts at 128).

**Limitations:** TTL is only a hint because it can be changed by the administrator.

---

## Challenge 6: Anonymous LDAP Query

**Status:** Limitation

**Command:**

```bash
ldapsearch -x -H ldap://192.168.56.108 -b 'dc=example,dc=com'
```

**Findings:** `Can't contact LDAP server (-1)`.

**Evidence:**

![Challenge 6 evidence](evidence/c06.png)

**Analysis:** No anonymous LDAP data is available. Port 389 did not appear as open in the version scan.

**Limitations:** The target does not run an LDAP service.

---

## Challenge 7: SMTP VRFY / EXPN

**Status:** Completed

**Command:**

```bash
(sleep 8; echo 'VRFY root'; sleep 2; echo 'EXPN admin'; sleep 2; echo 'VRFY nosuchuser123'; sleep 2; echo QUIT) | nc 192.168.56.108 25
```

**Findings:** `VRFY root` -> `252 2.0.0 root`; `EXPN admin` -> `502 command not recognized`; `VRFY nosuchuser123` -> `550 User unknown`. Banner: Postfix (Ubuntu).

**Evidence:**

![Challenge 7 evidence](evidence/c07.png)

**Analysis:** The different replies for a real and a fake name let an attacker test which users exist. EXPN is disabled. Disabling VRFY would close this.

**Limitations:** A 252 reply does not strictly confirm the account; it is the contrast with 550 that indicates it exists.

---

## Challenge 8: NTP Enumeration

**Status:** Limitation

**Command:**

```bash
ntpq -p 192.168.56.108
sudo nmap -n -sU -p123 --script ntp-info,ntp-monlist 192.168.56.108
```

**Findings:** `ntpq: command not found` on Kali. The Nmap check shows `123/udp closed`.

**Evidence:**

![Challenge 8 evidence](evidence/c08.png)

![Challenge 8 evidence](evidence/c08b.png)

**Analysis:** There is no NTP service to enumerate.

**Limitations:** `ntpq` is not installed, and the target does not run NTP.

---

## Challenge 9: FTP Banner

**Status:** Completed

**Command:**

```bash
echo QUIT | nc -w 5 192.168.56.108 21
```

**Findings:** `220 (vsFTPd 2.3.4)`

**Evidence:**

![Challenge 9 evidence](evidence/c09.png)

**Analysis:** The banner discloses the exact version. vsftpd 2.3.4 is associated with a known backdoored release (CVE-2011-2523).

**Limitations:** A banner can be faked. The backdoor was not tested.

---

## Challenge 10: Anonymous FTP Login

**Status:** Completed

**Command:**

```bash
printf 'ls\nbye\n' | ftp -a -v 192.168.56.108
```

**Findings:** `230 Login successful`. The directory listing returned no entries.

**Evidence:**

![Challenge 10 evidence](evidence/c10.png)

**Analysis:** Anyone can log in without an account. Anonymous access should be disabled unless it is needed.

**Limitations:** No files were visible; upload permission was not tested.

---

## Challenge 11: SMB NSE Enumeration

**Status:** Completed

**Command:**

```bash
nmap -n --script smb-os-discovery,smb-enum-users -p445 192.168.56.108
```

**Findings:** OS: Unix (Samba 3.0.20-Debian). Computer name `metasploitable`, domain `localdomain`. 35 accounts listed; only `msfadmin` and `user` are not marked disabled.

**Evidence:**

![Challenge 11 evidence](evidence/c11.png)

![Challenge 11 evidence](evidence/c11b.png)

**Analysis:** User names are disclosed without authentication, which helps password guessing. Samba 3.0.20 is old and has known vulnerabilities (e.g. CVE-2007-2447).

**Limitations:** The known vulnerability was not tested.

---

## Challenge 12: Enum4linux

**Status:** Completed

**Command:**

```bash
enum4linux -a 192.168.56.108
```

**Findings:** Null session allowed (empty username and password). 35 users. Shares: `print$`, `tmp`, `opt`, `IPC$`, `ADMIN$`. `tmp` can be mapped and listed anonymously.

**Evidence:**

![Challenge 12 evidence](evidence/c12_users.png)

![Challenge 12 evidence](evidence/c12_shares.png)

![Challenge 12 evidence](evidence/c12.png)

**Analysis:** Null sessions expose users and shares; restrict anonymous access in Samba.

**Limitations:** The password policy step stopped at a password prompt and was ended by the 300 s timeout, so groups and later sections were not collected.

---

## Challenge 13: NFS Exports

**Status:** Completed

**Command:**

```bash
showmount -e 192.168.56.108
```

**Findings:** `/ *`

**Evidence:**

![Challenge 13 evidence](evidence/c13.png)

**Analysis:** Critical: the whole root filesystem is exported to every host.

**Limitations:** The share was not mounted, so read/write permission was not verified.

---

## Challenge 14: SNMP NSE

**Status:** Limitation

**Command:**

```bash
sudo nmap -n -sU -p161 --script snmp-sysdescr,snmp-processes 192.168.56.108
```

**Findings:** `161/udp closed snmp`.

**Evidence:**

![Challenge 14 evidence](evidence/c14.png)

**Analysis:** No system description or process list can be obtained.

**Limitations:** The target does not run SNMP.

---

## Challenge 15: DNS Zone Transfer

**Status:** Limitation

**Command:**

```bash
dig @192.168.56.108 localdomain AXFR
```

**Findings:** `Transfer failed.`

**Evidence:**

![Challenge 15 evidence](evidence/c15.png)

**Analysis:** The server refused to transfer the zone, which is the secure behaviour.

**Limitations:** Only `localdomain` was tried, and `dnsrecon` was not run.

---

## Challenge 16: Version Detection

**Status:** Completed

**Command:**

```bash
nmap -n -sV 192.168.56.108
```

**Findings:** 23 open TCP ports, including vsftpd 2.3.4, OpenSSH 4.7p1, Postfix, BIND 9.4.2, Apache 2.2.8, Samba 3.x-4.x, ProFTPD 1.3.1, MySQL 5.0.51a, PostgreSQL 8.3, UnrealIRCd, Tomcat, and a root shell on 1524.

**Evidence:**

![Challenge 16 evidence](evidence/c16.png)

**Analysis:** Port 1524 (`bindshell`, "Metasploitable root shell") is the most serious exposure. Old versions should be updated and unused services closed.

**Limitations:** Versions come from service responses and only the default 1000 ports were scanned.

---

## Challenge 17: OS Detection

**Status:** Completed

**Command:**

```bash
sudo nmap -n -O 192.168.56.108
```

**Findings:** Linux 2.6.X (details: Linux 2.6.9 - 2.6.33), network distance 1 hop.

**Evidence:**

![Challenge 17 evidence](evidence/c17.png)

**Analysis:** The kernel family is long out of support.

**Limitations:** Nmap gave a version range and did not print an accuracy percentage.

---

## Challenge 18: Finger Enumeration

**Status:** Limitation

**Command:**

```bash
finger @192.168.56.108
```

**Findings:** `connect: Connection refused`.

**Evidence:**

![Challenge 18 evidence](evidence/c18.png)

**Analysis:** The finger service is disabled, so logged-in users are not disclosed.

**Limitations:** Nothing is listening on the finger port.

---

## Challenge 19: RPC Info

**Status:** Completed

**Command:**

```bash
rpcinfo -p 192.168.56.108
```

**Findings:** `portmapper` (111), `status`, `nfs` (2049), `nlockmgr`, `mountd` over TCP and UDP.

**Evidence:**

![Challenge 19 evidence](evidence/c19.png)

**Analysis:** RPC reveals the NFS-related services and their dynamic ports. Restrict port 111 with a firewall.

**Limitations:** Ports for `status`, `nlockmgr` and `mountd` change between boots.

---

## Challenge 20: DNSSEC Enumeration

**Status:** Limitation

**Command:**

```bash
nmap -n -sV -p53 --script=dns-nsec-enum --script-args dns-nsec-enum.domains=localdomain 192.168.56.108
```

**Findings:** ISC BIND 9.4.2. `No NSEC records found`.

**Evidence:**

![Challenge 20 evidence](evidence/c20.png)

**Analysis:** No NSEC chain can be walked, so no hidden names were disclosed.

**Limitations:** The lab zone is not signed with DNSSEC.

---

## Challenge 21: Windapsearch LDAP

**Status:** Completed

**Command:**

```bash
python3 windapsearch.py -d domain.local --dc-ip 192.168.56.107 -u administrator@domain.local -p ******** --groups
python3 windapsearch.py -d domain.local --dc-ip 192.168.56.107 -u administrator@domain.local -p ******** --da
```

**Findings:** The bind succeeded as `DOMAIN\Administrator`. 38 groups were found, including `Domain Admins`, `Enterprise Admins`, `Schema Admins` and `Domain Users`. `Domain Admins` has one member, `Administrator`. Full output is in `evidence/output/c21.txt` and `c21_da.txt`.

**Evidence:**

![Challenge 21 evidence](evidence/c21_da.png)

![Challenge 21 evidence](evidence/c21.png)

**Analysis:** Any valid domain login can list groups over LDAP, which shows an attacker which accounts to target. Keep privileged groups small and monitor unusual LDAP queries. The empty lab domain has only the default groups.

**Limitations:** Metasploitable 2 has no directory service and no Windows Server was available, so a Samba Active Directory domain controller (`domain.local`) was set up on the Kali VM itself. It is Active Directory-compatible but is not Windows Server. For this lab, `ldap server require strong auth = no` was set so that windapsearch could use a plain LDAP bind, which should not be used in production.

---

## Challenge 22: Correlation Table

**Status:** Completed

| Source | Username | Group | Notes |
|---|---|---|---|
| SMB (`nmap smb-enum-users`) | msfadmin (RID 3000) | Not retrieved | Account not disabled |
| SMB (`nmap smb-enum-users`) | user (RID 3002) | Not retrieved | Account not disabled |
| SMB (`nmap smb-enum-users`) | root (RID 1000) | Not retrieved | Marked disabled in Samba |
| RPC null session (`enum4linux`) | msfadmin, user, root (35 users in total) | Not retrieved | Confirms the Nmap list |
| SMTP (`VRFY`) | root | - | `252` reply, fake name got `550` |
| FTP (`ftp -a`) | anonymous | - | Login successful without an account |

**Evidence:**

![Challenge 22 evidence](evidence/c11.png)

![Challenge 22 evidence](evidence/c12_users.png)

![Challenge 22 evidence](evidence/c07.png)

![Challenge 22 evidence](evidence/c10.png)

**Analysis:** `root` appears in three independent sources (SMB, RPC, SMTP), which makes it a confirmed target name. `msfadmin` and `user` are the accounts most worth protecting because they are not disabled.

**Limitations:** LDAP and SNMP are not running on the target, so SMB, RPC, SMTP and FTP were used as sources. Group membership was not collected.

---

## Challenge 23: DNS Cache Snooping

**Status:** Completed

**Command:**

```bash
dig @192.168.56.108 www.google.com A +norecurse
dig @192.168.56.108 metasploitable.localdomain A +norecurse
```

**Findings:** Both returned `NOERROR`, `ANSWER: 0` and a referral to the 13 root servers.

**Evidence:**

![Challenge 23 evidence](evidence/c23.png)

**Analysis:** `+norecurse` asks the server to answer only from what it already holds. If someone had recently looked a name up through this server, the cached A record would be returned; here only a referral came back, so neither name was cached. The server still answered an outside client (flags `qr ra`), so snooping would be possible on a busy resolver.

**Limitations:** The lab has no internet, so a positive cache hit could not be demonstrated.

---

## Challenge 24: Wireshark OS Detection

**Status:** Completed

**Command:**

```bash
sudo tcpdump -i any -w c24.pcap 'host 192.168.56.108 and tcp port 80'
nc -z -w 2 192.168.56.108 80
wireshark -r c24.pcap
```

**Findings:** SYN/ACK from the target: TTL 64, window size 5792, MSS 1460, window scale 6, SACK permitted, timestamps.

**Evidence:**

![Challenge 24 evidence](evidence/c24_wireshark.png)

![Challenge 24 evidence](evidence/c24.png)

**Analysis:** TTL 64 with a 5792-byte window is typical of a Linux 2.6 kernel, which agrees with Challenge 17.

**Limitations:** Passive fingerprints are estimates and can be changed by tuning. The capture is in `evidence/c24.pcap`.

---

## Challenge 25: IKE Scan

**Status:** Limitation

**Command:**

```bash
sudo ike-scan 192.168.56.108
```

**Findings:** `0 returned handshake; 0 returned notify`.

**Evidence:**

![Challenge 25 evidence](evidence/c25.png)

**Analysis:** No authentication type, hash or encryption algorithm could be identified.

**Limitations:** The target does not run an IPsec VPN.

---

## Challenge 26: Full Enumeration Profile

**Status:** Completed (items with no service on the target are stated as such)

| Section | Result | Evidence |
|---|---|---|
| Open ports | 23 TCP: 21, 22, 23, 25, 53, 80, 111, 139, 445, 512, 513, 514, 1099, 1524, 2049, 2121, 3306, 5432, 5900, 6000, 6667, 8009, 8180 | Ch. 16 |
| OS fingerprint | Linux 2.6 (TTL 64, window 5792) | Ch. 5, 17, 24 |
| Service versions | See the version scan | Ch. 16 |
| SMB users / shares | 35 users; `print$`, `tmp`, `opt`, `IPC$`, `ADMIN$` | Ch. 11, 12 |
| DNS architecture | BIND 9.4.2, refers unknown names to root servers, zone transfer refused, no NSEC | Ch. 15, 20, 23 |
| LDAP users / groups | No LDAP service | Ch. 6 |
| NFS exports | `/ *` | Ch. 13 |
| SNMP | 161/udp closed | Ch. 4, 14 |
| NTP topology | 123/udp closed | Ch. 8, 28 |
| RPC services | portmapper, status, nfs, nlockmgr, mountd | Ch. 19 |

![Version scan](evidence/c16.png)
![SMB shares](evidence/c12_shares.png)
![NFS export](evidence/c13.png)
![RPC services](evidence/c19.png)

**Analysis:** The highest risks are the root shell on port 1524, the NFS export of `/`, and anonymous SMB and FTP access.

**Limitations:** UDP was checked only on ports 123 and 161, and TCP only on the default 1000 ports.

---

## Challenge 27: IPv6 Discovery

**Status:** Completed

**Command:**

```bash
ping -6 -c 3 'fe80::a00:27ff:fe6e:de06%eth0'
nmap -6 -n -sV 'fe80::a00:27ff:fe6e:de06%eth0'
sudo nmap -6 -n -O 'fe80::a00:27ff:fe6e:de06%eth0'
```

**Findings:** Address `fe80::a00:27ff:fe6e:de06` replies. Open over IPv6: 22 SSH, 53 DNS, 2121 ProFTPD, 5432 PostgreSQL. OS: Linux 2.6.18 - 2.6.34.

**Evidence:**

![Challenge 27 evidence](evidence/c27.png)

![Challenge 27 evidence](evidence/c27o.png)

**Analysis:** Some services are reachable over IPv6 too, so firewall rules must cover IPv6 as well as IPv4.

**Limitations:** A link-local address is only reachable from the same network segment.

---

## Challenge 28: NTP Trace

**Status:** Limitation

**Command:**

```bash
ntptrace 192.168.56.108
```

**Findings:** `ntptrace: command not found`.

**Evidence:**

![Challenge 28 evidence](evidence/c28.png)

**Analysis:** No time-server chain can be shown; UDP 123 is closed (Challenge 8).

**Limitations:** Tool not installed and no NTP service on the target.

---

## Challenge 29: SMTP Enumeration via Nmap

**Status:** Completed

**Command:**

```bash
nmap -n -p25 --script=smtp-enum-users,smtp-open-relay 192.168.56.108
nmap -n -p25 --script=smtp-enum-users --script-args 'smtp-enum-users.methods={VRFY}' 192.168.56.108
```

**Findings:** Open relay: the server does not seem to be an open relay. User enumeration: `RCPT returned a unhandled status code`; with VRFY only, `Couldn't find any accounts`.

**Evidence:**

![Challenge 29 evidence](evidence/c29.png)

![Challenge 29 evidence](evidence/c29b.png)

**Analysis:** Relaying is restricted. The script found no users although the manual test (Challenge 7) showed VRFY replies differ, so manual checking is still useful.

**Limitations:** The script result is inconclusive for user enumeration.

---

## Challenge 30: Final CTF Enumeration

**Status:** Partly achieved

| Category from the lab sheet | Result |
|---|---|
| OS is Linux | Yes (Ch. 17) |
| Dozens of open ports | Yes, 23 (Ch. 16) |
| SMB guest / null login | Yes (Ch. 12) |
| SNMP public string | No, port closed |
| DNS zone transfer | No, refused |
| LDAP anonymous bind | No, no LDAP service |
| NFS export | Yes, `/` rather than `/home` (Ch. 13) |
| SMTP VRFY shows valid users | Yes (Ch. 7) |
| IKE scan shows PSK | No, no response |
| IPv6 responds | Yes (Ch. 27) |
| NTP upstream servers | No, no NTP service |

**Findings:** 6 of the 11 listed categories were confirmed. Other findings on this target: anonymous FTP (Ch. 10), service versions (Ch. 16), RPC services (Ch. 19), SMB users and shares (Ch. 11, 12).

**Evidence:**

![Challenge 30 evidence](evidence/c17.png)

![Challenge 30 evidence](evidence/c16.png)

![Challenge 30 evidence](evidence/c12.png)

![Challenge 30 evidence](evidence/c13.png)

![Challenge 30 evidence](evidence/c07.png)

![Challenge 30 evidence](evidence/c27.png)

**Analysis:** The five missing categories are services this target does not offer or has configured to refuse.

**Limitations:** The sheet asks for 10 of 13 categories but lists 11 examples. Reaching more would need a target with SNMP, LDAP, IKE, NTP and an open zone transfer.
