

# Overview

**Goal:**

* Connect from Windows using Remote Desktop (RDP)
* Each user logs in with their own Ubuntu account
* Each user gets a separate Ubuntu GNOME desktop
* Supports multiple simultaneous users

**Tested On:**

* Ubuntu 22.04 LTS
* Ubuntu 24.04 LTS
* Windows Remote Desktop Client (mstsc)

---

# Architecture

```text
Windows PC
      │
      ▼
┌──────────────┐
│    XRDP      │
│ Port 3389    │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│ xorgxrdp     │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│ Ubuntu GNOME │
└──────────────┘
```

Each user receives:

```text
User A → Ubuntu Desktop Session A
User B → Ubuntu Desktop Session B
User C → Ubuntu Desktop Session C
```

---

# Step 1 — Update Ubuntu

```bash
sudo apt update
sudo apt upgrade -y
```

---

# Step 2 — Install Desktop Environment

Skip if Ubuntu Desktop is already installed.

```bash
sudo apt install ubuntu-desktop -y
```

Verify:

```bash
echo $XDG_CURRENT_DESKTOP
```

Expected:

```text
ubuntu:GNOME
```

---

# Step 3 — Install XRDP

```bash
sudo apt install xrdp xorgxrdp -y
```

Enable service:

```bash
sudo systemctl enable xrdp
sudo systemctl enable xrdp-sesman
```

Start services:

```bash
sudo systemctl start xrdp
sudo systemctl start xrdp-sesman
```

---

# Step 4 — Verify XRDP

Check status:

```bash
sudo systemctl status xrdp
sudo systemctl status xrdp-sesman
```

Expected:

```text
Active: active (running)
```

Verify port:

```bash
sudo ss -ltnp | grep 3389
```

Expected:

```text
LISTEN *:3389
```

---

# Step 5 — Configure Ubuntu Desktop Session

Backup:

```bash
sudo cp /etc/xrdp/startwm.sh /etc/xrdp/startwm.sh.bak
```

Edit:

```bash
sudo nano /etc/xrdp/startwm.sh
```

Replace entire file with:

```sh
#!/bin/sh

if test -r /etc/profile; then
    . /etc/profile
fi

unset DBUS_SESSION_BUS_ADDRESS
unset XDG_RUNTIME_DIR

exec gnome-session --session=ubuntu
```

Make executable:

```bash
sudo chmod +x /etc/xrdp/startwm.sh
```

Restart XRDP:

```bash
sudo systemctl restart xrdp
```

---

# Step 6 — Firewall Rules

Open RDP:

```bash
sudo ufw allow 3389/tcp
```

For LAN only:

```bash
sudo ufw allow from 10.1.1.0/24 to any port 3389 proto tcp
```

Verify:

```bash
sudo ufw status
```

---

# Step 7 — Create Users

Create user:

```bash
sudo adduser username
```

Example:

```bash
sudo adduser engineer1
sudo adduser engineer2
sudo adduser engineer3
```

Each user can now log in independently.

---

# Step 8 — Find Server IP

```bash
ip addr
```

Example:

```text
10.1.1.1
```

---

# Step 9 — Connect from Windows

Open:

```text
Win + R
```

Run:

```text
mstsc
```

Computer:

```text
10.1.1.1
```

Click:

```text
Connect
```

Login:

```text
Username: engineer1
Password: ********
```

---

# Step 10 — Verify Desktop

Expected:

* Ubuntu Dock
* Activities menu
* File Manager
* Firefox
* Terminal

Looks like a normal Ubuntu desktop.

---

# Common Troubleshooting

## XRDP Running But Cannot Connect

Check:

```bash
sudo ss -ltnp | grep 3389
```

Expected:

```text
LISTEN *:3389
```

---

## Test Locally

```bash
nc -vz 127.0.0.1 3389
nc -vz SERVER_IP 3389
```

Expected:

```text
succeeded
```

---

## Check Logs

```bash
sudo tail -f /var/log/xrdp.log
sudo tail -f /var/log/xrdp-sesman.log
```

---

## Windows Test

PowerShell:

```powershell
Test-NetConnection 10.1.1.1 -Port 3389
```

Expected:

```text
TcpTestSucceeded : True
```

---

# Critical Networking Issue We Encountered

### Symptom

Windows:

```text
Remote Desktop can't connect
```

XRDP:

```text
Active (running)
```

Port:

```text
3389 listening
```

Yet connection failed.

---