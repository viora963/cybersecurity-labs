# Labs 3 & 4: Linux audit and hardening

[← All labs](../README.md)

## Brief

**Scenario:** an outdated Linux server is exposed on the internal network. Show what an attacker can do with it, then reduce its attack surface.

**Objectives**

- Map the exposed services and rank the risks.
- Test the strength of remote access.
- Audit the system, harden it and measure the result.

**Environment:** a Kali Linux VM (`192.168.74.128`) and a Metasploitable 2 VM (`192.168.74.129`) on a private virtual network.

## Red team

### Scan

```bash
nmap -sV -sC -O -p- 192.168.74.129 -oN scan_initial.txt
```

The scan found 12 open ports. I picked five as the most critical:

| Port | Service | Version | Risk |
|---|---|---|---|
| 21 | FTP | vsftpd 2.3.4 | Backdoor giving a root shell (CVE-2011-2523) |
| 22 | SSH | OpenSSH 4.7p1 | Weak password, brute force |
| 23 | Telnet | Linux telnetd | Credentials sent in clear text |
| 80 | HTTP | Apache 2.2.8 | Outdated web server |
| 3306 | MySQL | 5.0.51a | Database exposed to the network |

The full scan reported these ports as `tcpwrapped`, without versions. The FTP version was confirmed from its banner (`220 (vsFTPd 2.3.4)`). I did not exploit the backdoor.

### SSH brute force

With the 14-million-word `rockyou.txt`, Hydra slowed to a few attempts per minute and the VM became unstable. I switched to a 7-word list and 2 parallel tasks to demonstrate the principle:

```text
$ hydra -l msfadmin -P /tmp/mini_wordlist.txt -t 2 ssh://192.168.74.129
[22][ssh] host: 192.168.74.129   login: msfadmin   password: msfadmin
1 of 1 target successfully completed, 1 valid password found
```

## Blue team

### Audit

The target had no internet access, so I installed Lynis on Kali and copied it over with `scp`. The first audit gave a hardening index of **59/100**, with 6 warnings and 55 suggestions:

```text
Hardening index : 59
Tests performed : 256
Plugins enabled : 0
```

The attack was visible in the logs, with failures seconds apart from Kali's address:

```text
$ sudo grep "Failed password" /var/log/auth.log
Oct 21 06:27:38 sshd[5606]: Failed password for msfadmin from 192.168.74.128
Oct 21 06:27:38 sshd[5608]: Failed password for msfadmin from 192.168.74.128
Oct 21 06:27:40 sshd[5606]: Failed password for msfadmin from 192.168.74.128
```

### Hardening

**SSH:** no root login, three attempts per connection, and a keep-alive interval.

```text
LoginGraceTime 120
PermitRootLogin no
MaxAuthTries 3
ClientAliveInterval 300
StrictModes yes
```

**Firewall:** drop everything by default, then allow loopback, established connections and SSH.

![iptables rules](images/iptables-rules.png)

**FTP:** the documented `/etc/init.d/vsftpd stop` failed because that script does not exist here. `netstat` showed that `xinetd` was listening on port 21, so I stopped that process and the port refused connections.

## Result

```text
$ nmap -Pn -p 21,22,23,80,3306 192.168.74.129
21/tcp   filtered ftp
22/tcp   open     ssh
23/tcp   filtered telnet
80/tcp   filtered http
3306/tcp filtered mysql
```

| Port | Before | After |
|---|---|---|
| 21, 23, 80, 3306 | open | filtered |
| 22 | open | open (intended) |

I checked these five ports rather than all 65,535, because a full rescan crashed the VM.

Lynis then gave **62/100**:

```text
Hardening index : 62
Tests performed : 274
Plugins enabled : 2
```

## Limits

- **59 and 62 are not strictly comparable.** The first audit ran without root (256 tests), the second in normal mode (274 tests, 2 plugins).
- **The weak password itself was not changed**, and SSH still accepts passwords. Key-only login would be the real fix.
- **The firewall rules and the stopped FTP service do not survive a reboot** as applied here.
- **The firewall rules cover IPv4 only.** IPv6 needs the same policy with `ip6tables`.

## Key takeaways

- A default-deny firewall reduces the attack surface more than fixing services one by one.
- Find out which process really owns a port before trying to stop it.
- A small, slow attack is sometimes the only one a fragile target can survive.
