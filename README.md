# Enterprise Network Automation with Ansible (GNS3 Lab)

Ansible project that automates the configuration, backup, and verification of a four-device enterprise network (2 routers, 2 switches) simulated in GNS3. Built as the capstone of the Advanced Network Technology Bootcamp at Tuwaiq Academy.


![Topology](Network_Topology.png)

## What it configures

| Site   | Devices | VLANs                                 | Subnets                                              |
|--------|---------|---------------------------------------|------------------------------------------------------|
| Site 1 | R1, S1  | 10 (IT), 20 (NOC), 30 (HELPDESK)      | 192.168.10.0/26, 192.168.10.64/26, 192.168.10.128/26 |
| Site 2 | R2, S2  | 40 (MARKETING), 50 (FINANCE), 60 (HR) | 192.168.20.0/26, 192.168.20.64/26, 192.168.20.128/26 |

- **Inter-VLAN routing** using router-on-a-stick (802.1Q subinterfaces)
- **DHCP** pools per VLAN with excluded address ranges
- **OSPF** (area 0) between R1 and R2 over a 10.0.0.0/30 link
- **Switch port hardening:** PortFast with BPDU Guard on access ports, native VLAN 999 on trunks, DTP disabled, and unused ports shut down in a blackhole VLAN (99)

## Files

| File              | Purpose                                  |
|-------------------|------------------------------------------|
| `deploy_all.yml`  | Configures R1, R2, S1, and S2 end to end |
| `backup.yml`      | Saves each device's running config to `backups/` with a timestamp |
| `verify.yml`      | Collects interface status, OSPF neighbors, routing table, DHCP pools and bindings, VLANs, trunks, and STP summary |
| `inventory.ini`   | Lab devices, grouped as `routers` and `switches` |
| `ansible.cfg`     | Ansible settings for the lab |
| `backups/`        | Sample running-config backups taken from the lab |

## Usage
Requirements: Ansible with the `cisco.ios` collection, and the lab devices reachable from the control node.

```bash
ansible-galaxy collection install cisco.ios
ansible-playbook deploy_all.yml
ansible-playbook verify.yml
ansible-playbook backup.yml
```

## Tools

GNS3, Ansible, Cisco IOS, Linux (control node)
