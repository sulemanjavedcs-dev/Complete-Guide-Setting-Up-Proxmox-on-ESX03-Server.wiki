# Complete Guide: Setting Up Proxmox on ESX03 Server

I'll guide you through the complete process of setting up Proxmox Virtual Environment on your ESX03 server in the server room.

## **Phase 1: Preparation & Hardware Assessment**

### Step 1: Gather Information About Current Hardware
Before starting, you need to document the existing server specifications:

**Visit the server room and check:**
- CPU type and cores (Intel Xeon recommended)
- RAM amount (minimum 4GB, recommended 8GB+)
- Storage drives (type: HDD/SSD, size)
- Network interfaces
- Current RAID configuration (if any)

**Take photos or notes of:**
- Cable connections
- Current screen displaying any active system
- BIOS/UEFI access key (usually DEL, F2, or F10)

---

## **Phase 2: Download & Prepare Installation Media**

### Step 2: Download Proxmox ISO
1. Go to: https://www.proxmox.com/de/downloads
2. Download **Proxmox VE ISO Installer** (latest stable version)
3. Save it to your computer (file will be ~1GB)

### Step 3: Create Bootable USB Drive
1. Download **Rufus** (portable version): https://rufus.ie/
2. Insert a USB drive (minimum 2GB - **all data will be erased!**)
3. Open Rufus:
   - **Device**: Select your USB drive
   - **Boot selection**: Click "SELECT" and choose the Proxmox ISO file
   - **Partition scheme**: GPT
   - **Target system**: UEFI (or BIOS if server is older)
4. Click **START**
5. Wait for completion (5-10 minutes)

---

## **Phase 3: Backup & Document Current Setup**

### Step 4: Document Current Configuration
**CRITICAL - Before touching anything:**
- Note down the current IP configuration (11.1.11.111)
- Check if there are any running services/VMs
- Document network gateway and DNS servers
- Take photos of physical cable connections

---

## **Phase 4: Installation Process**

### Step 5: Boot from USB Drive
1. Connect monitor and keyboard to ESX03 server
2. Insert the Proxmox USB drive
3. Restart the server
4. Press the boot menu key (usually **F11**, **F12**, or **ESC**)
5. Select the USB drive from boot menu
6. Wait for Proxmox installer to load

### Step 6: Install Proxmox
Once the Proxmox installer boots:

**Screen 1 - Welcome:**
- Select **"Install Proxmox VE"** (graphical mode)

**Screen 2 - EULA:**
- Read and click **"I agree"**

**Screen 3 - Target Harddisk:**
- Select the target hard drive for installation
- Click **"Options"** if you want to configure:
  - Filesystem: **ext4** (recommended) or ZFS (for advanced setups)
  - **IMPORTANT**: This will erase all data on selected disk!

**Screen 4 - Location and Time Zone:**
- Country: **Germany**
- Time zone: **Europe/Berlin**
- Keyboard layout: **German** (or your preference)

**Screen 5 - Administration Password:**
- Set a **strong root password** (write it down securely!)
- Confirm password
- Enter admin email: your email address

**Screen 6 - Network Configuration:**
This is crucial - use the existing IP:
- **Management Interface**: Select the active network interface (usually eth0)
- **Hostname (FQDN)**: `esx03.smartfactory.local` (or similar)
- **IP Address**: `11.1.11.111`
- **Netmask**: (probably `255.255.255.0` or `/24` - confirm with network admin)
- **Gateway**: (ask network admin - probably `11.1.11.1`)
- **DNS Server**: (ask network admin - probably `11.1.11.1` or `8.8.8.8`)

**Screen 7 - Summary:**
- Review all settings carefully
- Click **"Install"**

**Installation takes 5-15 minutes**

### Step 7: First Boot
1. Remove USB drive when prompted
2. Server will reboot automatically
3. You'll see a console screen with:
   - IP address to access web interface
   - Example: `https://11.1.11.111:8006`

---

## **Phase 5: Initial Configuration via Web Interface**

### Step 8: Access Proxmox Web Interface
1. On your computer, open a web browser
2. Navigate to: `https://11.1.11.111:8006`
3. You'll see a security warning (self-signed certificate) - proceed anyway
4. Login screen appears:
   - **Username**: `root`
   - **Password**: (the password you set during installation)
   - **Realm**: Linux PAM standard authentication

### Step 9: Initial Setup Configuration
After first login:

**1. Dismiss Subscription Notice:**
- You'll see a "No valid subscription" popup
- Click **"OK"** (Proxmox is free, subscription is optional for enterprise support)

**2. Update Package Repositories:**
- Go to: **Datacenter** → **esx03** → **Updates** → **Repositories**
- Disable the "enterprise" repository (requires subscription)
- Add "no-subscription" repository if not present:
  - Click **"Add"**
  - Select **"No-Subscription"**

**3. Update System:**
- Go to **Updates** → **Refresh**
- Click **"Upgrade"** if updates are available
- Open **Shell** (top right) and run:
  ```bash
  apt update && apt dist-upgrade -y
  ```

**4. Configure Storage:**
- Go to **Datacenter** → **Storage**
- Verify local storage is configured
- Add additional storage if needed

---

## **Phase 6: Post-Installation Best Practices**

### Step 10: Security & Optimization

**1. Configure Firewall:**
- Go to **Datacenter** → **Firewall**
- Enable firewall
- Configure rules to allow only necessary access

**2. Create Backups:**
- Set up backup storage location
- Schedule automatic VM backups

**3. Test Network Connectivity:**
- From Shell, test: `ping 8.8.8.8`
- Test access from Smart Factory Lab network

**4. Documentation:**
- Create a document with:
  - Root password (store securely)
  - IP address and access URL
  - Storage configuration
  - Network settings

---

## **Phase 7: Verify Everything Works**

### Step 11: Create Test VM
1. Download an ISO (e.g., Ubuntu Server) to test
2. Upload ISO to Proxmox
3. Create a small test VM
4. Verify it boots and has network access

---

## **Troubleshooting Common Issues**

**Problem: Can't access web interface**
- Check cable connections
- Verify IP address: from server console, run `ip addr show`
- Ping the server from your computer

**Problem: No internet access**
- Verify gateway setting
- Check DNS configuration
- Test: `ping 8.8.8.8` from Proxmox shell

**Problem: Subscription warning annoying**
- Disable by editing: `/etc/apt/sources.list.d/pve-enterprise.list`

---

## **Important Contacts & Resources**

- **Proxmox Documentation**: https://pve.proxmox.com/pve-docs/
- **Community Forum**: https://forum.proxmox.com/
- **Network Admin**: (Contact Mr. Lutz for gateway/DNS info)

---

## **Final Checklist**

Before considering the task complete:
- [ ] Hardware specs documented
- [ ] Proxmox installed successfully
- [ ] Web interface accessible at 10.1.33.116:8006
- [ ] System updated to latest version
- [ ] Network connectivity verified
- [ ] Test VM created and working
- [ ] Documentation created with passwords and settings
---
