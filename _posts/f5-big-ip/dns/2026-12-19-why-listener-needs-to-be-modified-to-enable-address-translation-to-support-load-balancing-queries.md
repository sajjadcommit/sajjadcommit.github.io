---
title: "When to Enable Address Translation on F5 BIG-IP DNS Listener"
description: "Why BIG-IP DNS listeners drop or fail to load balance DNS queries to backend pool members until Address Translation is enabled—and how packet flow changes."
date: 2026-12-19 04:15:00 -0500
categories: [F5 BIG-IP, DNS]
tags: [f5, big-ip-dns, gtm, listener, address-translation, load-balancing, tcpdump, tmsh]
mermaid: true
---

When configuring an F5 BIG-IP DNS (formerly GTM) Listener to load balance DNS queries across a pool of backend DNS servers, a common lab and production gotcha is seeing queries hit the Listener's IP address yet never receive an answer—even when the pool members are marked **Available (Green)**.

In most cases, the root cause is that **Address Translation** is disabled on the DNS Listener.

---

## 1. The Lab Symptom
Consider a standard DNS load-balancing topology:
* **BIG-IP DNS Listener IP:** `10.10.10.53` (UDP/TCP port `53`)
* **DNS Pool (`dns_servers_pool`):**
  * `172.16.20.11:53`
  * `172.16.20.12:53`
* **Default BIG-IP DNS Listener Behavior:** When you create a basic DNS Listener in the GUI or `tmsh`, **Address Translation** is disabled by default (unlike a standard LTM Virtual Server, where Address Translation is enabled by default).

When a client sends a query (`dig @10.10.10.53 https://example.com`), BIG-IP selects a pool member (`172.16.20.11`), forwards the frame to that server's MAC address, and waits. The client eventually times out (`connection timed out; no servers could be reached`).

---

## 2. Why It Happens Under the Hood
Under the hood, a BIG-IP DNS Listener creates an underlying **LTM Virtual Server** listening on port `53`. How BIG-IP handles the Layer 3 IP header depends entirely on the **Address Translation** toggle:

```mermaid
flowchart LR
    Client["Client<br/>192.168.1.50"] -->|"Dst IP: 10.10.10.53:53"| BIGIP["BIG-IP DNS Listener<br/>10.10.10.53"]
    BIGIP -->|"Address Translation OFF<br/>Dst IP STILL 10.10.10.53"| PoolOff["Backend DNS Server<br/>172.16.20.11<br/>(Drops packet: not my IP)"]
    BIGIP -->|"Address Translation ON (DNAT)<br/>Dst IP rewritten to 172.16.20.11"| PoolOn["Backend DNS Server<br/>172.16.20.11<br/>(Accepts & answers query)"]
```

### When Address Translation is Disabled (Default)
* **No Destination NAT (DNAT):** BIG-IP preserves the original destination IP (`10.10.10.53`) in the IP header and only rewrites the Layer 2 destination MAC address to match `172.16.20.11`.
* **Why the Backend Drops It:** When `172.16.20.11` receives the packet, its network stack inspects the destination IP (`10.10.10.53`), sees that it does not match any local interface IP on the server, and silently drops the packet.
* **When Keeping It Off Makes Sense:** Leaving Address Translation disabled is intended for **Direct Server Return (DSR / nPath)** architectures—where the Listener IP (`10.10.10.53`) is explicitly configured on each backend DNS server's loopback interface (`lo`) so the server accepts the packet and replies directly to the client.

### When Address Translation is Enabled
* **Destination NAT (DNAT) Occurs:** BIG-IP translates the packet's destination IP from the Listener VIP (`10.10.10.53`) to the chosen pool member's IP (`172.16.20.11`).
* **Symmetry Requirement (SNAT):** Because the backend DNS server now sees a packet destined for its own IP (`172.16.20.11`), it accepts and processes the DNS query. *(Note: Make sure BIG-IP is either the backend server's default gateway or **Source Address Translation (SNAT Auto Map)** is also enabled on the Listener so return traffic flows back through BIG-IP rather than asymmetrically to the client.)*

---

## 3. How to Fix It (GUI & `tmsh`)

### Option A: BIG-IP Configuration Utility (GUI)
1. Navigate to **DNS > Delivery > Listeners > Listener List** and click your Listener name.
2. In the **Configuration** dropdown at the top, switch from **Basic** to **Advanced**.
3. Check the box for **Address Translation** (and **Port Translation** if your pool members listen on a non-standard port).
4. Under **Source Address Translation**, select **Auto Map** if the backend DNS servers do not route return traffic through BIG-IP.
5. Click **Update**.

<!-- Paste your Listener Advanced Configuration screenshot here using Ctrl + Alt + V -->
![](/assets/img/posts/2026-12-19-why-listener-needs-to-be-modified-to-enable-address-translation-to-support-load-balancing-queries/2026-12-19-why-listener-needs-to-be-modified-to-enable-address-translation-to-support-load-balancing-queries-2026-12-19-04-46-08.png)
### Option B: `tmsh` CLI
Inspect the current Listener settings and enable address translation directly:

```bash
# Verify current translation state
tmsh list gtm listener <listener_name> translate-address translate-port

# Enable Address Translation (and Port Translation if needed)
tmsh modify gtm listener <listener_name> translate-address enabled translate-port enabled

# Save configuration
tmsh save sys config
```

---

## 4. Verification (`tcpdump` & `dig`)

### Packet Capture Proof (`tcpdump`)
Run a capture on BIG-IP (`tcpdump -nni 0.0:nnn port 53`) while sending a test query to compare the egress packet before and after enabling Address Translation:

```text
# BEFORE (Address Translation Disabled) - Egress packet still carries Listener VIP as Dst IP:
04:10:12.104512 IP 192.168.1.50.54321 > 10.10.10.53.53: 41209+ A? https://example.com. (33)

# AFTER (Address Translation Enabled) - Egress packet Dst IP translated to Pool Member IP:
04:12:45.882104 IP 10.10.10.1.54321 > 172.16.20.11.53: 58912+ A? https://example.com. (33)
04:12:45.883019 IP 172.16.20.11.53 > 10.10.10.1.54321: 58912* 1/0/0 A 10.20.30.40 (49)
```

### Client Query Verification (`dig`)
```bash
dig @10.10.10.53 https://example.com +short
10.20.30.40
```

---

## Key Takeaways
* **DNS Listeners default to `translate-address disabled`**, which assumes DSR/loopback VIP configuration on backend DNS servers.
* **Standard routed pool members require `translate-address enabled`** so BIG-IP rewrites the destination IP to the selected pool member.
* **Pair with SNAT Auto Map** whenever BIG-IP is not inline as the default gateway for your backend DNS servers to prevent asymmetric routing drops.
