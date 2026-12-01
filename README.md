# Home Lab: Segmented Network Architecture + SIEM Pipeline

A virtual "company network" built in a home lab to practice defending a real environment: pfSense splits the network into isolated zones, and a Wazuh SIEM collects logs from every machine so that attacks can be detected, investigated, and written up.

---

## The Problem

Most security coursework teaches attacks and defenses in isolation. Real defenders work across a whole network: they decide what traffic is allowed between segments, collect logs from many systems, and have to tell a real attack apart from noise. This lab recreates that environment end to end, so I can launch an attack and then follow it through the firewall and the SIEM the way a SOC analyst would.

The core scenario: an attacker compromises a public-facing web server in the DMZ and tries to pivot into the internal LAN. The firewall blocks the lateral movement, and the SIEM records each stage (reconnaissance, brute-force attempts, and the blocked pivot) for an incident report.

---

## Key Features

- **Zone-based segmentation:** three VLANs (DMZ, LAN, Management) behind a pfSense firewall, with deny-by-default rules between zones
- **Centralized logging:** Wazuh agents on Linux and Windows hosts, plus pfSense firewall logs forwarded over syslog
- **Windows endpoint telemetry:** Sysmon for process creation, network connection, and logon events
- **Custom detection rules:** Wazuh rules written for the lab's attack scenarios and mapped to MITRE ATT&CK techniques
- **Repeatable attack scenarios:** port scanning, SSH brute force, failed Windows logins, privilege escalation, and lateral movement
- **Incident reporting:** each detected attack is documented with a timeline, evidence, and response steps

---

## Architecture

### Zones

| Zone | VLAN | Purpose |
|---|---|---|
| LAN | 10 | Trusted internal assets; simulates the corporate environment |
| DMZ | 20 | Public-facing services; isolated from the internal network |
| Management | 30 | Admin-only; hosts the SIEM and analyst workstation |

### Firewall Rules

| Source | Destination | Action | Reason |
|---|---|---|---|
| DMZ | LAN | **BLOCK** | Prevent lateral movement from a compromised DMZ host |
| LAN | DMZ | ALLOW (HTTP/S only) | Internal access to web services |
| Management | All zones | ALLOW | SIEM log collection and admin access |
| Internet | DMZ | ALLOW (HTTP/S only) | Public access to the web server |
| Internet | LAN | **BLOCK** | No direct external access to internal assets |

### Data Flow

```
 Attacker (Kali) ──► pfSense WAN ──► DMZ web server ──X──► LAN hosts
                          │                 │                  │
                     syslog (514/udp)   Wazuh agent        Wazuh agent + Sysmon
                          │                 │                  │
                          └────────► Wazuh manager (Management VLAN) ◄───┘
                                           │
                                     Wazuh dashboard ──► analyst
```

---

## Technologies

| Category | Tool |
|---|---|
| Hypervisor | Proxmox VE |
| Firewall / router | pfSense |
| SIEM | Wazuh (manager, indexer, and dashboard on one VM) |
| Endpoint telemetry | Sysmon (Windows) |
| Log shipping | Wazuh agents, syslog from pfSense |
| Traffic analysis | Wireshark, tcpdump |
| Attack simulation | Nmap, Hydra, Metasploit |
| Diagramming | draw.io |

---

## Building the Lab

**Hardware:** one host that can run Proxmox VE, with enough RAM for 4 or more VMs (the Wazuh VM alone needs about 8 GB).

1. **Install Proxmox VE** on the host and make the main Linux bridge VLAN-aware.
2. **Create the pfSense VM** with two network interfaces: one for WAN and one trunk to the VLAN-aware bridge.
3. **Add VLANs 10, 20, and 30** on the pfSense trunk interface, give each one a gateway address and a DHCP range, and enter the firewall rules from the table above.
4. **Create the Wazuh VM** on VLAN 30 and run the all-in-one installer:
   ```bash
   curl -sO https://packages.wazuh.com/4.x/wazuh-install.sh
   sudo bash ./wazuh-install.sh -a
   ```
5. **Enroll agents** on the LAN and DMZ hosts from the Wazuh dashboard (Agents, then Deploy new agent), and install Sysmon on the Windows hosts.
6. **Forward pfSense logs** by pointing pfSense remote logging (Status, System Logs, Settings) at the Wazuh manager on port 514/udp and enabling a syslog listener in the manager's `ossec.conf`.
7. **Create the attacker VM** (Kali Linux) on the WAN side.

---

## Usage: Attack Scenarios

Each scenario is run from the attacker VM and then investigated in the Wazuh dashboard.

| # | Scenario | Example command | Expected detection |
|---|---|---|---|
| 01 | Port scan | `nmap -sS -p- <dmz-web-ip>` | pfSense blocks logged; scan pattern alert |
| 02 | SSH brute force | `hydra -l admin -P rockyou.txt ssh://<dmz-web-ip>` | Repeated `sshd` authentication failures escalate to a brute-force alert |
| 03 | Failed Windows logins | Repeated bad passwords against a LAN host | Windows Event ID 4625 threshold alert |
| 04 | Privilege escalation | Abuse of a misconfigured `sudo` rule on a Linux host | Sudo command alert from the host's auth log |
| 05 | Lateral movement | Pivot from the DMZ web server toward a LAN host | pfSense DMZ to LAN block events, correlated with the DMZ host's activity |

---

## Testing and Validation

The lab is validated by running each attack scenario and confirming that:

1. the expected alert appears in Wazuh with the correct source host and timestamp,
2. the blocked traffic appears in the pfSense logs for scenarios that cross zones, and
3. no DMZ host can open a connection to the LAN (checked with `nc -zv <lan-host-ip> 22` from the DMZ, which should time out).

---

## My Role

Solo project. I designed the network, built and configured every VM, wrote the detection rules, ran the attack scenarios, and wrote the documentation.

---

## Skills Demonstrated

- Network segmentation and zone-based firewall design (pfSense)
- VLAN configuration and traffic isolation
- SIEM deployment and log pipeline construction (Wazuh)
- Custom detection rule authoring mapped to MITRE ATT&CK
- Attack simulation and adversary emulation
- Incident reporting and technical documentation
- Packet capture and traffic analysis (Wireshark)

---

*All attack simulations were run in an isolated lab environment against machines I own and operate.*
