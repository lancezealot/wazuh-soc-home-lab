# 01 - VirtualBox Dual-Adapter Network Setup

## 📌 Architecture Overview
To balance internet access for updates with strict network isolation for simulated attacks, every VM in this lab uses a **Dual-Adapter configuration** in Oracle VirtualBox:

* **Adapter 1 — NAT (`10.0.2.0/24`):** Handles outbound internet traffic (OS updates, Wazuh repository downloads, Sysmon, and threat intelligence feeds) without exposing VMs to the external LAN.
* **Adapter 2 — Host-Only (`192.168.56.0/24`):** Provides an isolated, static-IP internal network for Wazuh agent-to-manager telemetry, simulated attack traffic, and secure SSH/web dashboard access from the host machine.

---

## 🌐 IP Addressing Plan

| Hostname | Role | Adapter 1: NAT (DHCP) | Adapter 2: Host-Only (Static) | Subnet Mask |
| :--- | :--- | :--- | :--- | :--- |
| `host-machine` | Physical Workstation | Host LAN | `192.168.56.1` | `255.255.255.0` |
| `wazuh-server` | Wazuh Manager / Dashboard | `10.0.2.15` | `192.168.56.10` | `255.255.255.0` |
| `win10-endpoint` | Windows 10 Monitored Host | `10.0.2.15` | `192.168.56.20` | `255.255.255.0` |
| `ubuntu-endpoint` | Ubuntu Monitored Host | `10.0.2.15` | `192.168.56.30` | `255.255.255.0` |
| `kali-attacker` | Adversary Simulation VM | `10.0.2.15` | `192.168.56.40` | `255.255.255.0` |

> **Routing Rule:** Always leave **Default Gateway** and **DNS** empty on Adapter 2 (Host-Only). This ensures Windows and Linux route all internet requests out of Adapter 1 (NAT) while keeping internal lab traffic strictly on `192.168.56.0/24`.

---

## 🛠️ Step 1: Create the VirtualBox Host-Only Network
1. Open **Oracle VirtualBox** and go to **File** -> **Tools** -> **Network Manager** (`Ctrl + H`).
2. Select the **Host-only Networks** tab and click **Create** (or select your existing `vboxnet0` / `VirtualBox Host-Only Ethernet Adapter`).
3. Under **Adapter**, choose **Configure Adapter Manually**:
   * **IPv4 Address:** `192.168.56.1`
   * **IPv4 Network Mask:** `255.255.255.0`
4. Open the **DHCP Server** tab and **uncheck** *Enable Server* so static IP assignments remain permanent across reboots.
5. Click **Apply**.

---

## 🖥️ Step 2: Configure Dual Adapters on Each VM
Power off each VM (`wazuh-server`, `win10-endpoint`, `ubuntu-endpoint`, `kali-attacker`), open **Settings** -> **Network**, and apply the dual-adapter layout:

### Adapter 1 (Internet Access)
* **Enable Network Adapter:** Checked
* **Attached to:** `NAT`

### Adapter 2 (Internal SOC Network)
* **Enable Network Adapter:** Checked
* **Attached to:** `Host-only Adapter`
* **Name:** `vboxnet0` (Linux/macOS) or `VirtualBox Host-Only Ethernet Adapter` (Windows)
* **Advanced -> Promiscuous Mode:** `Allow VMs` *(recommended for packet inspection or IDS testing)*

---

## ⚙️ Step 3: Assign Static IPs Inside Each Guest OS

### 1. Ubuntu (`wazuh-server` & `ubuntu-endpoint`)
1. Check your interface names (`enp0s3` = Adapter 1 NAT, `enp0s8` = Adapter 2 Host-Only):
   ```bash
   ip -br a
   ```
2. Open the Netplan configuration file:
   ```bash
   sudo nano /etc/netplan/00-installer-config.yaml
   ```
3. Configure Adapter 1 for DHCP and Adapter 2 with a static IP (example shown for `wazuh-server`; use `192.168.56.30/24` for `ubuntu-endpoint`):
   ```yaml
   network:
     version: 2
     ethernets:
       enp0s3:
         dhcp4: true
         dhcp6: true
         match:
           macaddress: 08:00:27:9e:05:8c
         set-name: enp0s3
       enp0s8:
         dhcp4: no
         addresses:
           - 192.168.56.10/24
   ```
4. Test and apply the configuration:
   ```bash
   sudo netplan try
   sudo netplan apply
   ip -br a
   ```

### 2. Windows 10 (`win10-endpoint`)
1. Open **Control Panel** -> **Network and Internet** -> **Network and Sharing Center** -> **Change adapter settings**.
2. Right-click the Host-Only adapter (`Ethernet 2`) -> **Properties**.
3. Double-click **Internet Protocol Version 4 (TCP/IPv4)** and select **Use the following IP address**:
   * **IP address:** `192.168.56.20`
   * **Subnet mask:** `255.255.255.0`
   * **Default gateway:** *(Leave blank)*
4. Click **OK** to save.

### 3. Kali Linux (`kali-attacker`)
1. Open **Network Manager** (top-right panel) -> **Edit Connections**.
2. Select `Wired connection 2` (Adapter 2) -> **IPv4 Settings**.
3. Set **Method** to `Manual`, click **Add**, and enter:
   * **Address:** `192.168.56.40`
   * **Netmask:** `255.255.255.0`
   * **Gateway:** *(Leave blank)*
4. Save and reconnect `Wired connection 2`.

---

## ✅ Step 4: Dual-Adapter Verification & Firewall Rules
Verify both network paths before deploying Wazuh:

1. **Adapter 1 (NAT) Internet Check:**
   ```bash
   ping -c 3 8.8.8.8
   ```
2. **Adapter 2 (Host-Only) Internal Lab Check:**
   From each endpoint and the host machine, verify reachability to `wazuh-server`:
   ```bash
   ping 192.168.56.10
   ```
   *(On Windows 10, enable **File and Printer Sharing (Echo Request - ICMPv4-In)** in Windows Defender Firewall if ICMP replies are blocked.)*
3. **Host-Only Management & Wazuh Ports (`wazuh-server` UFW):**
   Restrict management access strictly to the Host-Only subnet (`192.168.56.0/24`):
   ```bash
   sudo ufw allow from 192.168.56.0/24 to any port 22 proto tcp    # SSH from host
   sudo ufw allow from 192.168.56.0/24 to any port 443 proto tcp   # Wazuh Dashboard
   sudo ufw allow from 192.168.56.0/24 to any port 1514 proto tcp  # Wazuh Agent Logs
   sudo ufw allow from 192.168.56.0/24 to any port 1515 proto tcp  # Wazuh Agent Enrollment
   sudo ufw enable
   ```
