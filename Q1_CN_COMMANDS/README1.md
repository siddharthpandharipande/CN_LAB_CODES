
# Computer Networks – Important 20 Commands

This README contains 20 important Computer Networks commands used in Linux and Windows, along with their explanations, syntax and uses.

---

## 1. ipconfig

**Explanation:** Displays the IP configuration of a computer.

**Syntax:**
```bash
ipconfig
```

**Use:** To check the IP address, subnet mask and default gateway in Windows.

---

## 2. ifconfig

**Explanation:** Displays and configures network interfaces in Linux.

**Syntax:**
```bash
ifconfig
```

**Use:** To check the IP address and network interface details.

---

## 3. ip addr

**Explanation:** Displays the IP addresses assigned to network interfaces.

**Syntax:**
```bash
ip addr
```

**Use:** To view IPv4 and IPv6 addresses in Linux.

---

## 4. hostname

**Explanation:** Displays the name of the computer.

**Syntax:**
```bash
hostname
```

**Use:** To identify a computer on a network.

---

## 5. hostname -I

**Explanation:** Displays the IP addresses assigned to the system.

**Syntax:**
```bash
hostname -I
```

**Use:** To quickly find the system's IP address in Linux.

---

## 6. ping

**Explanation:** Checks whether another device is reachable over a network.

**Syntax:**
```bash
ping google.com
```

**Use:** To test network connectivity and check response time.

---

## 7. traceroute

**Explanation:** Displays the path taken by packets to reach a destination.

**Syntax:**
```bash
traceroute google.com
```

**Use:** To identify network hops between the source and destination.

---

## 8. tracepath

**Explanation:** Traces the network path and helps identify the Path MTU.

**Syntax:**
```bash
tracepath google.com
```

**Use:** To troubleshoot routing and packet-size-related network problems.

---

## 9. mtr

**Explanation:** Combines the functionality of ping and traceroute.

**Syntax:**
```bash
mtr google.com
```

**Use:** To monitor packet loss and network latency across different network hops.

---

## 10. iftop

**Explanation:** Displays real-time network bandwidth usage.

**Syntax:**
```bash
sudo iftop
```

**Use:** To monitor incoming and outgoing network traffic and identify connections using bandwidth.

---

## 11. ip route

**Explanation:** Displays the routing table of the system.

**Syntax:**
```bash
ip route
```

**Use:** To check available network routes and the default gateway.

---

## 12. arp

**Explanation:** Displays the mapping between IP addresses and MAC addresses.

**Syntax:**
```bash
arp -a
```

**Use:** To view IP-to-MAC address mappings stored in the ARP cache.

---

## 13. nslookup

**Explanation:** Finds the IP address associated with a domain name using DNS.

**Syntax:**
```bash
nslookup google.com
```

**Use:** To perform DNS lookups and troubleshoot DNS problems.

---

## 14. netstat

**Explanation:** Displays network connections, listening ports and network statistics.

**Syntax:**
```bash
netstat -an
```

**Use:** To check active network connections and listening ports.

---

## 15. tcpdump

**Explanation:** Captures and displays network packets travelling through an interface.

**Syntax:**
```bash
sudo tcpdump -i any
```

**Use:** To capture and analyze network traffic for troubleshooting.

---

## 16. ssh

**Explanation:** Provides secure remote login and communication between computers.

**Syntax:**
```bash
ssh username@IP_address
```

**Use:** To remotely access and manage another computer securely.

---

## 17. nmap

**Explanation:** Scans a network to discover devices, open ports and running services.

**Syntax:**
```bash
nmap 192.168.1.1
```

**Use:** To discover active devices and identify open ports on an authorized network.

---

## 18. iptables

**Explanation:** Manages firewall rules to control incoming and outgoing network traffic.

**Syntax:**
```bash
sudo iptables -L
```

**Use:** To view firewall rules and manage network traffic filtering.

---

## 19. nftables

**Explanation:** Provides a modern Linux framework for configuring firewall rules.

**Syntax:**
```bash
sudo nft list ruleset
```

**Use:** To view and manage firewall rules in Linux.

---

## 20. curl

**Explanation:** Transfers data between a computer and a server using URLs.

**Syntax:**
```bash
curl https://google.com
```

**Use:** To test HTTP/HTTPS connectivity and retrieve data from web servers.

---

# Quick Revision Table

| No. | Command | Main Purpose |
|---|---|---|
| 1 | ipconfig | IP configuration in Windows |
| 2 | ifconfig | Network interface details |
| 3 | ip addr | Display IP addresses |
| 4 | hostname | Display computer name |
| 5 | hostname -I | Display system IP |
| 6 | ping | Test connectivity |
| 7 | traceroute | Trace network path |
| 8 | tracepath | Trace path and MTU |
| 9 | mtr | Monitor packet loss and latency |
| 10 | iftop | Monitor bandwidth |
| 11 | ip route | Display routing table |
| 12 | arp | IP-to-MAC mapping |
| 13 | nslookup | DNS lookup |
| 14 | netstat | Network connections |
| 15 | tcpdump | Capture network packets |
| 16 | ssh | Secure remote login |
| 17 | nmap | Network and port scanning |
| 18 | iptables | Firewall management |
| 19 | nftables | Modern firewall management |
| 20 | curl | Transfer data using URLs |

---

# Important Notes

1. `ipconfig` is a Windows command. Its common Linux alternative is `ip addr`.

2. `tracert` is the Windows equivalent of Linux `traceroute`.

3. Some Linux commands such as `iftop`, `mtr`, `tcpdump` and `nmap` may require separate installation.

4. Commands using `sudo` require appropriate administrator permissions.

5. `iptables` and `nftables` are firewall management tools.

6. Use network scanning and packet capturing commands only on networks you are authorized to test.

---

**End of Computer Networks Commands**
