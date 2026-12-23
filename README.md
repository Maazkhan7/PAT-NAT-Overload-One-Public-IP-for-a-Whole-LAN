<div align="center">

# 🔀 PAT (NAT Overload): One Public IP for a Whole LAN

### Access List Control: Full Network vs a Single Host · Cisco Packet Tracer

![Cisco](https://img.shields.io/badge/Cisco-IOS-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Packet Tracer](https://img.shields.io/badge/Packet%20Tracer-Lab-049fd9?style=for-the-badge)
![NAT](https://img.shields.io/badge/NAT-PAT%20%2F%20Overload-red?style=for-the-badge)
![Ports](https://img.shields.io/badge/Uses-Port%20Numbers-orange?style=for-the-badge)
![ACL](https://img.shields.io/badge/ACL-Selects%20hosts-purple?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-CCNA-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Verified-success?style=for-the-badge)

*Many private hosts, one public address, told apart by port numbers.*

</div>

---

## 📑 Table of Contents
1. [Overview](#-overview)
2. [Topology](#-topology)
3. [Addressing Table](#-addressing-table)
4. [Static vs Dynamic vs PAT](#-static-vs-dynamic-vs-pat)
5. [How PAT Works](#-how-pat-works)
6. [Configuration](#-configuration)
7. [Verification: Stage by Stage](#-verification-stage-by-stage)
8. [Port Collision: PAT in Action](#-port-collision-pat-in-action)
9. [Reading the Debug Output](#-reading-the-debug-output)
10. [Full Network vs Single Host](#-full-network-vs-single-host)
11. [Key Takeaways](#-key-takeaways)
12. [Troubleshooting Notes](#-troubleshooting-notes)
13. [Next Labs](#-next-labs)
14. [Author](#-author)

---

## 🎯 Overview

Static NAT needs one public address **per host**. Dynamic NAT is limited by the **size of its pool**. **PAT (Port Address Translation)**, also called **NAT overload**, removes both limits: every private host is translated to the **same single public address**, and **port numbers** keep their sessions apart.

The lab has two phases:

| Phase | Access list | Who is translated |
|---|---|---|
| **1. Full network** | `access-list 1 permit 192.168.1.0 0.0.0.255` | All hosts in 192.168.1.0/24 |
| **2. Single host** | `access-list 1 permit host 192.168.1.4` | Only PC0 |

| Item | Detail |
|---|---|
| NAT type | **PAT / NAT overload** |
| NAT router | Router0, hostname `NAT-ROUTER` |
| Inside interface | GigabitEthernet0/0 (`ip nat inside`) |
| Outside interface | Serial0/0/0 (`ip nat outside`) |
| Public address used | **1.1.1.1** (the router's own serial address) |
| ISP router | Router1, 1.1.1.2 |

---

## 🗺 Topology

![Network topology](images/topology.png)

```
   ┌────────────── Private Network ───────────────┐          ┌──── ISP ────┐
   │                                              │          │             │
   │   PC0 192.168.1.4  PC1 192.168.1.3  PC2 192.168.1.2     │             │
   │          \              |             /      │          │             │
   │            ┌───────────────────────┐         │          │             │
   │            │   Switch0 (2950-24)   │         │          │             │
   │            └──────────┬────────────┘         │          │             │
   │                       │                      │          │             │
   │               Gi0/0 192.168.1.1              │          │             │
   │               ip nat INSIDE                  │          │             │
   │                 ┌─────┴──────┐ Se0/0/0 1.1.1.1 ━━━━━⚡━━━ 1.1.1.2  ┌────────┐
   │                 │  Router0   │ ip nat OUTSIDE   │          │        │Router1 │
   │                 │ NAT-ROUTER │ (public IP)      │          │        │  ISP   │
   │                 └────────────┘                  │          │        └────────┘
   └──────────────────────────────────────────────┘          └─────────────┘

   PC0, PC1, PC2  ══ all appear as ══►  1.1.1.1  (different port numbers)
```

---

## 📋 Addressing Table

| Device | Interface | IP Address | Role |
|---|---|---|---|
| Router0 (NAT-ROUTER) | GigabitEthernet0/0 | 192.168.1.1/24 | Private gateway, **NAT inside** |
| Router0 (NAT-ROUTER) | Serial0/0/0 | **1.1.1.1** | WAN link, **NAT outside**, **the public IP** |
| Router1 (ISP) | Serial | 1.1.1.2 | ISP side of the WAN link |
| PC0 | NIC | 192.168.1.4/24 | Inside host |
| PC1 | NIC | 192.168.1.3/24 | Inside host |
| PC2 | NIC | 192.168.1.2/24 | Inside host |

---

## 📚 Static vs Dynamic vs PAT

| | Static NAT | Dynamic NAT | **PAT / Overload (this lab)** |
|---|---|---|---|
| Mapping | 1 private ↔ 1 public, fixed | 1 private → 1 public from a **pool** | **Many private → 1 public** |
| Public addresses needed | One per host | One per **active** host | **One in total** |
| Distinguished by | Address | Address | **Address + port** |
| Limit | One public per host | Pool size | About 64,000 ports |
| Needs a pool? | No | ✅ Yes | ❌ No (uses the interface address) |
| Typical use | Servers | Small pools | **Home and office Internet access** |

---

## 🧠 How PAT Works

```
 192.168.1.3:5 ──┐                                      ┌── 1.1.1.2
 192.168.1.4:9 ──┼──►  NAT-ROUTER  ──►  1.1.1.1:5 ...   │   sees ONE source
 192.168.1.2:5 ──┘      (port table)     1.1.1.1:9       │   address: 1.1.1.1
                                         1.1.1.1:1024 ───┘
```

1. An inside host sends traffic. The router rewrites the **source address** to the public address (1.1.1.1).
2. The router also keeps (or changes) the **port / identifier** and records the pair in its translation table.
3. When the reply returns to 1.1.1.1:port, the table tells the router **which inside host** it belongs to, and the destination is rewritten back.
4. If two hosts use the **same port**, the router gives one of them a **new port** so the entries never clash.

> For ICMP (ping), the number after the colon is the **ICMP identifier**, which PAT uses like a port number.

---

## ⚙️ Configuration

### Phase 1: PAT for the full network

```
NAT-ROUTER(config)# access-list 1 permit 192.168.1.0 0.0.0.255
NAT-ROUTER(config)# ip nat inside source list 1 interface s0/0/0 overload

NAT-ROUTER(config)# interface gigabitEthernet 0/0
NAT-ROUTER(config-if)# ip nat inside
NAT-ROUTER(config-if)# exit

NAT-ROUTER(config)# interface serial 0/0/0
NAT-ROUTER(config-if)# ip nat outside
NAT-ROUTER(config-if)# end
```

### Phase 2: PAT for a single host

```
NAT-ROUTER(config)# no access-list 1
NAT-ROUTER(config)# access-list 1 permit host 192.168.1.4
NAT-ROUTER(config)# end
NAT-ROUTER# clear ip nat translation *
NAT-ROUTER# write memory
```

> ⚠️ ACL lines are **appended**. Adding `permit host 192.168.1.4` on top of the old `/24` line would leave the whole network permitted. Remove the old list first, then recreate it. Run `show access-lists` to confirm only the host line remains.

### Basic connectivity
> Replace this block with the routing you actually used.

```
NAT-ROUTER(config)# ip route 0.0.0.0 0.0.0.0 1.1.1.2
```

### Debugging (used for the proof)

```
NAT-ROUTER# debug ip nat
IP NAT debugging is on
```
> Turn debugging off afterwards with `undebug all`.

### Config breakdown

| Command | Purpose |
|---|---|
| `access-list 1 permit 192.168.1.0 0.0.0.255` | Selects the whole inside LAN for translation |
| `ip nat inside source list 1 interface s0/0/0 overload` | Translates matching sources to the **address of Serial0/0/0**. **`overload`** makes it PAT |
| `interface gigabitEthernet 0/0` + `ip nat inside` | Marks the private side |
| `interface serial 0/0/0` + `ip nat outside` | Marks the public side |

> Compare with Dynamic NAT: `ip nat inside source list 1 pool test`. PAT replaces `pool test` with `interface s0/0/0` and adds `overload`.

---

## ✅ Verification: Stage by Stage

## Phase 1: full network permitted

### 🟢 Stage 1: PC0 reaches the ISP router

```
C:\> ping 1.1.1.2

Reply from 1.1.1.2: bytes=32 time=1ms TTL=254  (x4)

Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
Minimum = 1ms, Maximum = 1ms, Average = 1ms
```

**Annotations**
- 4 sent, 4 received: the translated traffic gets there and back.
- **TTL 254**: the ISP router replies with 255, and the NAT router (one hop) lowers it to 254.

---

### 🔍 Stage 2: PC0's translation in the debug output

```
NAT:  s=192.168.1.4->1.1.1.1, d=1.1.1.2 [6]
NAT*: s=1.1.1.2, d=1.1.1.1->192.168.1.4 [2]
NAT:  s=192.168.1.4->1.1.1.1, d=1.1.1.2 [7]
NAT*: s=1.1.1.2, d=1.1.1.1->192.168.1.4 [3]
NAT:  s=192.168.1.4->1.1.1.1, d=1.1.1.2 [8]
NAT*: s=1.1.1.2, d=1.1.1.1->192.168.1.4 [4]
NAT:  s=192.168.1.4->1.1.1.1, d=1.1.1.2 [9]
NAT*: s=1.1.1.2, d=1.1.1.1->192.168.1.4 [5]
```

**Annotations**
- **Outbound** (`NAT:`): the source 192.168.1.4 becomes **1.1.1.1**. This is the router's own public address, and no pool was needed.
- **Inbound** (`NAT*:`): the reply's destination 1.1.1.1 is rewritten back to 192.168.1.4.

---

### 🔍 Stage 3: Several hosts, one public address

```
NAT*: s=1.1.1.2, d=1.1.1.1->192.168.1.3 [12]
NAT:  s=192.168.1.3->1.1.1.1, d=1.1.1.2 [9]       ← PC1 → 1.1.1.1
NAT*: s=1.1.1.2, d=1.1.1.1->192.168.1.3 [13]

NAT:  s=192.168.1.2->1.1.1.1, d=1.1.1.2 [6]       ← PC2 → 1.1.1.1
NAT:  s=1.1.1.1, d=1.1.1.2->1.1.1.2 [6]
NAT*: s=1.1.1.2->1.1.1.2, d=1.1.1.1 [14]
NAT*: s=1.1.1.2, d=1.1.1.1->192.168.1.2 [14]
NAT:  s=192.168.1.2->1.1.1.1, d=1.1.1.2 [7]
  ... (same pattern for [8], [9], [15] to [17])
```

**Annotations**
- **PC1 and PC2 are both translated to the same address, 1.1.1.1.** With Dynamic NAT each host would have received a different pool address.
- For PC2, Packet Tracer prints extra lines such as `d=1.1.1.2->1.1.1.2`. The IP address does not change there. These most likely reflect the **port / ID remapping** explained in [Port Collision](#-port-collision-pat-in-action).

---

### 📊 Stage 4: NAT statistics

```
NAT-ROUTER# show ip nat statistics
Total translations: 12 (0 static, 12 dynamic, 12 extended)
Outside Interfaces: Serial0/0/0
Inside Interfaces: GigabitEthernet0/0
Hits: 28  Misses: 49
Expired translations: 16
Dynamic mappings:
```

| Field | Value | Meaning |
|---|---|---|
| Total translations | **12** | Live entries |
| **12 dynamic** | 12 | Created by traffic (not typed in) |
| **12 extended** | 12 | **Port-aware entries. This is the sign of PAT** (earlier NAT labs showed 0 extended) |
| Inside / Outside | Gi0/0 / Se0/0/0 | Marked correctly ✅ |
| Hits | 28 | Packets that matched an existing entry |
| Misses | 49 | Packets with no entry yet, where each new flow triggers one |
| Expired | 16 | Entries that already timed out |

---

### 📋 Stage 5: The translation table

```
NAT-ROUTER# show ip nat translations
Pro   Inside global     Inside local       Outside local    Outside global
icmp  1.1.1.1:1024      192.168.1.2:5      1.1.1.2:5        1.1.1.2:1024
icmp  1.1.1.1:1025      192.168.1.2:6      1.1.1.2:6        1.1.1.2:1025
icmp  1.1.1.1:1026      192.168.1.2:7      1.1.1.2:7        1.1.1.2:1026
icmp  1.1.1.1:1027      192.168.1.2:8      1.1.1.2:8        1.1.1.2:1027
icmp  1.1.1.1:10        192.168.1.4:10     1.1.1.2:10       1.1.1.2:10
icmp  1.1.1.1:11        192.168.1.4:11     1.1.1.2:11       1.1.1.2:11
icmp  1.1.1.1:12        192.168.1.4:12     1.1.1.2:12       1.1.1.2:12
icmp  1.1.1.1:5         192.168.1.3:5      1.1.1.2:5        1.1.1.2:5
icmp  1.1.1.1:6         192.168.1.3:6      1.1.1.2:6        1.1.1.2:6
icmp  1.1.1.1:7         192.168.1.3:7      1.1.1.2:7        1.1.1.2:7
icmp  1.1.1.1:8         192.168.1.3:8      1.1.1.2:8        1.1.1.2:8
icmp  1.1.1.1:9         192.168.1.4:9      1.1.1.2:9        1.1.1.2:9
```

**Annotations**
- Every **inside global** address is **1.1.1.1**. Only the number after the colon differs.
- The router tells the hosts apart by that number: 192.168.1.4 uses 9 to 12, and 192.168.1.3 uses 5 to 8.
- The first four rows are the interesting ones: see the next section.

---

### 🔢 Stage 6: Access-list hit counter

```
NAT-ROUTER# show access-lists
Standard IP access list 1
    10 permit 192.168.1.0 0.0.0.255 (56 match(es))
```

**Annotation:** 56 packets from inside hosts matched the permit line and were handed to NAT. In NAT, the ACL **selects** traffic and does not block anything.

---

## Phase 2: one host permitted

### 🔧 Stage 7: Change the ACL to a single host

```
NAT-ROUTER(config)# access-list 1 p
NAT-ROUTER(config)# access-list 1 permit h
NAT-ROUTER(config)# access-list 1 permit host 192.168.1.4
NAT-ROUTER(config)# do wr
Building configuration...
[OK]
```

**Annotation:** The ACL now names one host, **192.168.1.4 (PC0)**. Remember to remove the old `/24` line first (see the warning in the configuration section).

---

### 🟢 Stage 8: Only PC0 is translated

```
NAT:  s=192.168.1.4->1.1.1.1, d=1.1.1.2 [18]
NAT*: s=1.1.1.2, d=1.1.1.1->192.168.1.4 [30]
NAT:  s=192.168.1.4->1.1.1.1, d=1.1.1.2 [19]
NAT*: s=1.1.1.2, d=1.1.1.1->192.168.1.4 [31]
NAT:  s=192.168.1.4->1.1.1.1, d=1.1.1.2 [20]
NAT*: s=1.1.1.2, d=1.1.1.1->192.168.1.4 [32]
NAT:  s=192.168.1.4->1.1.1.1, d=1.1.1.2 [21]
NAT*: s=1.1.1.2, d=1.1.1.1->192.168.1.4 [33]
```

**Annotation:** PC0 is still translated to 1.1.1.1. This is the host the ACL permits.

### 🔴 Stage 9: PC1 and PC2 are no longer translated

```
PC1 / PC2 > ping 1.1.1.2
→ (paste your screenshot here: expected failure, with no NAT lines for 192.168.1.3 or 192.168.1.2)
```

**Annotation (expected):** Hosts that do not match the ACL are **not translated**. Their private source addresses cannot be routed back by the ISP, so their pings fail.

---

## 🔢 Port Collision: PAT in Action

PC1 and PC2 sent pings that used the **same identifiers (5 to 8)**. If PAT translated both of them to `1.1.1.1:5`, replies could not be told apart.

| Inside local | Inside global | What PAT did |
|---|---|---|
| 192.168.1.3:5 to 8 | 1.1.1.1:**5 to 8** | Kept the original numbers (first come) |
| 192.168.1.4:9 to 12 | 1.1.1.1:**9 to 12** | Kept the original numbers (no clash) |
| 192.168.1.2:5 to 8 | 1.1.1.1:**1024 to 1027** | **5 to 8 were already taken, so PAT assigned new ones** |

```
 PC1  192.168.1.3:5  ──►  1.1.1.1:5      ✅ keeps its number
 PC2  192.168.1.2:5  ──►  1.1.1.1:1024   🔁 same number, so PAT picks a new one
```

For PC2's entries, the outside global column also shows `1.1.1.2:1024 to 1027`, which means the identifier was remapped on that side as well. This is why the table never has two entries with the same inside global address **and** number.

---

## 🔎 Reading the Debug Output

```
NAT:  s=192.168.1.4->1.1.1.1, d=1.1.1.2 [18]
       │        │        │        │       └─ IP identification of the packet
       │        │        │        └─ destination (unchanged)
       │        │        └─ source AFTER translation (the one public address)
       │        └─ source BEFORE translation (inside local)
       └─ no asterisk: normal (process-switched) path

NAT*: s=1.1.1.2, d=1.1.1.1->192.168.1.4 [30]
 │                  │          └─ destination AFTER translation (back to the private host)
 │                  └─ destination BEFORE translation (the public address)
 └─ asterisk: fast-switching path (this is the reply)
```

> The debug shows only **addresses**. The port or ID changes are visible in `show ip nat translations`.

---

## ⚖️ Full Network vs Single Host

| | Phase 1: full network | Phase 2: one host |
|---|---|---|
| ACL line | `permit 192.168.1.0 0.0.0.255` | `permit host 192.168.1.4` |
| Hosts translated | PC0, PC1, PC2 (any 192.168.1.x) | PC0 only |
| Public addresses used | 1 (1.1.1.1) | 1 (1.1.1.1) |
| Port remapping needed | Yes, when ports clash | Rarely, since only one host |
| Wildcard mask | `0.0.0.255` (last octet free) | `host` = `0.0.0.0` (exact match) |
| Use case | Normal office or home LAN | Only one device may go out |

---

## 💡 Key Takeaways

| # | Takeaway |
|---|---|
| 1 | **PAT = many private hosts → one public address**, separated by port numbers |
| 2 | The keyword **`overload`** turns Dynamic NAT into PAT |
| 3 | `interface s0/0/0` uses the router's own address, so **no pool** is needed |
| 4 | **Extended** entries in the table are the port-based ones |
| 5 | If two hosts use the same port, PAT **assigns a new one** automatically |
| 6 | The ACL in NAT **selects** who is translated: the whole LAN or one host |
| 7 | Hosts that don't match the ACL are **not translated** |
| 8 | To narrow an ACL, **remove the old line first**, then clear the translations |

---

## 🛠 Troubleshooting Notes

| Symptom | Check |
|---|---|
| Nothing is translated | Are `ip nat inside` and `ip nat outside` on the correct interfaces? |
| Inside hosts can't reach the ISP | Is the ACL correct? Is there a route to the ISP? |
| Too many hosts still translated after narrowing the ACL | The old `/24` line may still be there. Check `show access-lists` |
| Old translations persist | `clear ip nat translation *` |
| Missing `overload` | Without it, the command behaves as Dynamic NAT and needs a pool |
| Only the first host works | Is `overload` typed correctly? Check `show ip nat statistics` |
| Debug floods the screen | Run `undebug all` |

---

## 🚀 Next Labs

- [x] Static NAT ✅
- [x] Dynamic NAT with a pool and an access list ✅
- [x] PAT / NAT overload: full network and single host ✅
- [ ] Static NAT for a server with inbound access (port forwarding)
- [ ] PAT with a pool of public addresses
- [ ] NAT with a Standard ACL vs an Extended ACL

---

## 📸 Screenshots

**NAT router ping**

![NAT router ping](images/01-nat-router-ping.png)

**NAT router configuration**

![NAT router configuration](images/02-nat-router-configuration.png)

**NAT router NAT statistics NAT translations**

![NAT router NAT statistics NAT translations](images/03-nat-router-nat-statistics-nat-translations.png)

**NAT router access lists**

![NAT router access lists](images/04-nat-router-access-lists.png)

**NAT router configuration**

![NAT router configuration](images/05-nat-router-configuration.png)

**NAT router configuration**

![NAT router configuration](images/06-nat-router-configuration.png)

---

## 👨‍💻 Author

**Maaz Khan**
CCNA-certified Network & NOC Engineer · Lower Dir, KPK, Pakistan

[![LinkedIn](https://img.shields.io/badge/LinkedIn-maazkhanms-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/maazkhanms)
[![GitHub](https://img.shields.io/badge/GitHub-maazkhanms-181717?style=for-the-badge&logo=github)](https://github.com/maazkhanms)

⭐ If this lab helped you, give the repo a star!
