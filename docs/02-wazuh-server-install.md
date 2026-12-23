# 02 - Wazuh Server Installation & Configuration

## 📌 Overview
This guide documents the all-in-one deployment of the **Wazuh Stack** (**Wazuh Indexer**, **Wazuh Manager**, and **Wazuh Dashboard**) on `wazuh-server` (`192.168.56.10`). Deploying all three components on a single Ubuntu Server VM keeps resource overhead manageable in VirtualBox while providing full SIEM/XDR functionality.

---

## 💻 Minimum VM Hardware Requirements
Before running the installer, verify `wazuh-server` meets these specifications in VirtualBox:

* **Operating System:** Ubuntu Server 22.04 / 24.04 LTS (64-bit)
* **CPU:** 4 vCPUs
* **RAM:** 8 GB *(minimum 4 GB if tuning JVM heap size—see Step 5)*
* **Storage:** 50 GB dynamically allocated VDI
* **Network Interfaces:**
  * `enp0s3` (Adapter 1 - NAT): Active with internet access
  * `enp0s8` (Adapter 2 - Host-Only): Static IP `192.168.56.10/24`

---

## 🛠️ Step 1: Prepare the Ubuntu Server
Connect via SSH from your host machine (`ssh user@192.168.56.10`) and update system packages:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl tar apt-transport-https lsb-release gnupg
```

Verify your Host-Only IP is active before installing so SSL certificates bind cleanly to `192.168.56.10`:

```bash
ip -4 addr show enp0s8
```

---

## 🚀 Step 2: Run the Wazuh Installation Assistant
Create a dedicated working directory so installation logs and credential archives remain organized:

```bash
mkdir -p ~/wazuh-install && cd ~/wazuh-install
```

Download and run the official all-in-one Wazuh Installation Assistant:

* **For Wazuh 5.x (Latest):**
  ```bash
  curl -sO https://packages.wazuh.com/production/5.x/installation-assistant/wazuh-install-5.0.0.sh && sudo bash ./wazuh-install-5.0.0.sh -a -id
  ```
* *(Alternative)* **For Wazuh 4.x (4.14 LTS):**
  ```bash
  curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
  sudo bash ./wazuh-install.sh -a -i
  ```

> **Flag Notes:** `-a` installs the all-in-one stack (Indexer, Manager, Dashboard), `-id` / `-i` automatically installs missing OS dependencies, and `-as 192.168.56.10` adds the Host-Only IP as a Subject Alternative Name (SAN) on the generated certificates.

---

## 🔑 Step 3: Save Generated Admin Credentials
When the installation completes, the terminal outputs the randomly generated `admin` password. All system passwords are also stored inside `wazuh-install-files.tar`.

Extract and view the credentials file:

```bash
sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
# Note: On Wazuh 5.x, credentials are stored in wazuh-install-files/credentials.env
# Note: Use sudo su - if error is showing
```

> **Security Tip:** Store the `admin` password in a local password manager and delete or restrict permissions on `wazuh-install-files.tar` (`chmod 600 wazuh-install-files.tar`). Never commit this archive to GitHub.

---

## ✅ Step 4: Verify Services & Dashboard Access
1. Confirm all three core services are `active (running)`:
   ```bash
   sudo systemctl status wazuh-indexer wazuh-manager wazuh-dashboard --no-pager
   ```
2. Verify the Wazuh Manager internal daemons are running:
   ```bash
   sudo /var/ossec/bin/wazuh-control status
   ```
3. Open a web browser on your **host machine** and navigate to:
   ```text
   https://192.168.56.10
   ```
4. Accept the self-signed TLS certificate warning (`Advanced` -> `Proceed to 192.168.56.10`) and log in with username `admin` and your extracted password.

---

## ⚙️ Step 5: Optional JVM Heap Tuning (For 4 GB–6 GB RAM Labs)
If your host machine has limited RAM and `wazuh-indexer` crashes with Out-Of-Memory (OOM) errors, cap the Java Virtual Machine (JVM) heap size to 1 GB–2 GB:

1. Edit the JVM options file:
   ```bash
   sudo nano /etc/wazuh-indexer/jvm.options
   ```
2. Adjust the `-Xms` (initial) and `-Xmx` (maximum) heap values to match ~25–30% of your VM's allocated RAM (e.g., `2g` on an 8 GB VM, or `1g` on a 4 GB VM):
   ```text
   -Xms2g
   -Xmx2g
   ```
3. Restart the indexer service to apply:
   ```bash
   sudo systemctl restart wazuh-indexer
   ```

---

## 📸 Post-Install Checklist
- [ ] All three services (`wazuh-indexer`, `wazuh-manager`, `wazuh-dashboard`) show `active (running)`
- [ ] Dashboard loads over `https://192.168.56.10` from the host browser
- [ ] Take a VirtualBox **Snapshot** (`Clean-Wazuh-Install`) before onboarding agents and testing custom rules
