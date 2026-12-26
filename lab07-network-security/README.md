# Lab 7: Network attacks and defences

[← All labs](../README.md)

## Brief

**Scenario:** a small company network still uses HTTP and Telnet. Show what an insider can intercept or disrupt, then close each hole.

**Objectives**

- Demonstrate sniffing, man-in-the-middle and denial of service.
- Detect and block attacks with an IDS and an IPS.
- Encrypt the traffic, segment access and check what remains visible.

**Environment:** an isolated Docker network with a server (`10.10.0.10`), a victim that logs in every 8 seconds (`10.10.0.20`) and a Kali attacker (`10.10.0.66`).

## Part 1: attacks

| Attack | What it gave | Property threatened |
|---|---|---|
| Sniffing | Intranet and router passwords, session cookie | Confidentiality |
| ARP spoofing / MITM | The same data, from the attacker's own machine | Confidentiality, integrity |
| SYN flood | A saturated connection queue | Availability |

### Sniffing

From the attacker's port, `tcpdump` captured **0 packets**: a switch only sends frames to the port that needs them. From a mirror port, everything was readable. This is the router's Telnet session, password included:

![Telnet session in clear text in Wireshark](images/telnet-cleartext.png)

### ARP spoofing and man-in-the-middle

ARP has no authentication, so a machine accepts replies it never asked for. The attacker claims to be the server, and the victim's ARP cache changes:

```text
before   10.10.0.10 lladdr 2e:d3:1c:5f:d0:ab    (server)
during   10.10.0.10 lladdr ce:e1:07:80:a8:e5    (attacker)
```

![Victim traffic captured by the attacker](images/mitm-capture.png)

With `ip_forward=1` the attacker relays the traffic, so the victim's logs still say `HTTP ok`. With `0`, the connection would break and the attack would be noticed.

### SYN flood

```bash
hping3 -S -p 80 -a 10.10.0.99 --flood 10.10.0.10
```

| | Normal | During attack |
|---|---|---|
| Half-open connections | 0 | 97 |
| `TcpExtListenDrops` | 0 | 2,716,641 |

The source address is spoofed so that nobody answers the server and each slot stays blocked. The queue was saturated and connections were dropped in bulk, but in my environment a single `curl` could still get through.

## Part 2: defences

### 1. Detect: Suricata as an IDS

Three rules raise alerts for a password in an HTTP form, a Telnet login, and more than 200 SYN packets per second. All three fired. Suricata does not see ARP here, so I used `tshark` to spot the duplicate addresses.

An IDS only receives a **copy** of the traffic: it sees the attack but cannot stop it.

### 2. Block: Suricata as an IPS

Placed in line through `NFQUEUE`, Suricata drops any source sending more than 30 SYN in 60 seconds. During the flood, half-open connections stayed at 0 and `curl` returned 200.

Two side effects I tested:

- **False positive:** a rule blocking the word `admin` on port 23 also locked out the real administrator.
- **Fail-closed:** with the IPS stopped, all TCP traffic to the server stopped too.

### 3. SYN cookies

`net.ipv4.tcp_syncookies=1` lets the server encode the connection state in its reply instead of reserving a slot. With the IPS off and the queue full (129), `curl` still answered in 2 ms, and the kernel had sent 9,131 cookies. Unlike the IPS rule, this does not depend on the attacker's address.

### 4. Encrypt: HTTPS and SSH

The intranet moved to HTTPS and Telnet was replaced by SSH, with keys only, no root and a forced command. The same capture now shows only encrypted data:

![TLS 1.3 traffic in Wireshark](images/tls-encrypted.png)

I compared the server's SSH fingerprint through a separate channel before trusting it. Without that step, a man in the middle could present their own key.

### 5. VPN and static ARP

Even encrypted, the traffic still showed who talks to whom, and on which ports.

| Defence active | What the MITM attacker sees |
|---|---|
| HTTPS + SSH | Addresses, ports 443 and 22, volumes |
| + WireGuard | One encrypted UDP flow on port 51820 |
| + static ARP entries | **0 packets** |

Static ARP does not scale. Company networks use DHCP snooping, Dynamic ARP Inspection and 802.1X instead.

### 6. Firewall

```sh
iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -p icmp -j ACCEPT
iptables -A INPUT -i eth0 -p tcp --dport 443 -s 10.10.0.0/24 -j ACCEPT
iptables -A INPUT -i eth0 -p udp --dport 51820 -s 10.10.0.20 -j ACCEPT
iptables -A INPUT -i wg0 -p tcp -m multiport --dports 22,443 -s 10.99.0.2 -j ACCEPT
iptables -P INPUT DROP
```

These rules cover IPv4 only. On a network with IPv6, `ip6tables` needs the same policy, or the firewall can be bypassed.

SSH is now reachable only through the VPN. The attacker no longer gets the SSH banner, the intranet still answers the LAN, and the victim still works.

## Key takeaways

- Each defence has a precise limit that the next one covers. That is defence in depth in practice.
- Fixing the cause (SYN cookies) beats blocking the symptom (one address).
- An IPS can cause an outage by itself, so tune rules in IDS mode first.
- Encryption protects content, not metadata.
