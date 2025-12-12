
## Quick summary (what you'll end up with)

* `websockify` serves the noVNC web client and proxies WebSocket to a VM's VNC TCP port (5900 + display).
* Example mapping (recommended):

  * VM 100 (VNC port 5901) → web port **6080**
  * VM 101 (VNC port 5902) → web port **6081**
  * VM 102 (VNC port 5903) → web port **6082**
* Browser usage: `http://<HOST_IP>:6080/vnc.html` → Host=`<HOST_IP>`, Port=`5901`, Encrypt=`OFF`.

---

## 1) Install noVNC & websockify

Run on the Proxmox host as root:

```bash
apt update
apt install -y novnc websockify python3-websockify
```

Verify files:

```bash
ls -la /usr/share/novnc
which websockify
```

---

## 2) Ensure the VM has a VNC port

You can either explicitly set QEMU to listen on a port, or use the Proxmox-managed VNC backend.

**Option A — Explicit VNC port (recommended for clarity)**
Edit the VM config `/etc/pve/qemu-server/<vmid>.conf` and add at the end:

```
args: -vnc 0.0.0.0:1
```

This makes the VM display `:1` → TCP port `5901` on the host. Replace `:1` with `:2` for `5902`, etc.

Then fully stop and start the VM:

```bash
qm shutdown <vmid>
qm start <vmid>
```

**Option B — Use the existing Proxmox VNC backend**
Check which ports are listening:

```bash
ss -tlnp | egrep "kvm|590"
```

Find the correct `590x` for your VM.

**Set a VNC password (recommended):**

```bash
qm monitor <vmid>
# at prompt:
set_password vnc <strong-password> -d vnc
expire_password vnc never -d vnc
quit
```

---

## 3) Manual run (quick test)

Run websockify in foreground to test and see messages:

```bash
/usr/bin/websockify --web=/usr/share/novnc 0.0.0.0:6080 localhost:5901
```

Then on the host verify listener and fetch the page:

```bash
ss -tlnp | grep 6080
curl -I http://<HOST_IP>:6080/vnc.html
```

From a client browser on the same network open:

```
http://<HOST_IP>:6080/vnc.html
```

noVNC settings:

* Host: `<HOST_IP>`
* Port: `5901`
* Path: (leave empty)
* Encrypt: OFF

**Run in background (quick):**

```bash
nohup /usr/bin/websockify --web=/usr/share/novnc 0.0.0.0:6080 localhost:5901 > /var/log/websockify-6080.log 2>&1 &
```

---

## 4) Make it persistent: systemd service (recommended)

Create a simple unit per VM. Example for VM100 (5901 → 6080):

Create `/etc/systemd/system/novnc-100.service` with:

```ini
[Unit]
Description=noVNC WebSocket Proxy for VM 100 (5901)
After=network.target

[Service]
Type=simple
ExecStart=/usr/bin/websockify --web=/usr/share/novnc 0.0.0.0:6080 localhost:5901
Restart=on-failure
User=root
LimitNOFILE=4096

[Install]
WantedBy=multi-user.target
```

Enable and start it:

```bash
systemctl daemon-reload
systemctl enable --now novnc-100.service
systemctl status novnc-100.service
```

Repeat by creating `novnc-101.service` (6081→5902), `novnc-102.service` (6082→5903), etc.

**Tip:** Use descriptive names (e.g., novnc-100) so you remember which VM each service maps to.

---

## 5) Multiple VMs — mapping and examples

**Manual background commands (three VMs):**

```bash
nohup /usr/bin/websockify --web=/usr/share/novnc 0.0.0.0:6080 localhost:5901 > /var/log/websockify-6080.log 2>&1 &
nohup /usr/bin/websockify --web=/usr/share/novnc 0.0.0.0:6081 localhost:5902 > /var/log/websockify-6081.log 2>&1 &
nohup /usr/bin/websockify --web=/usr/share/novnc 0.0.0.0:6082 localhost:5903 > /var/log/websockify-6082.log 2>&1 &
```

**systemd approach:** create one service file per VM (change ports and filenames accordingly) and `systemctl enable --now` each.

---

## 6) Firewall: open the ports (Proxmox pve-firewall)

Allow the web ports for your LAN only. Example (LAN 192.168.0.0/24):

```bash
# allow web ports
pve-firewall allow port=6080 proto=tcp
pve-firewall allow port=6081 proto=tcp
pve-firewall allow port=6082 proto=tcp
# optionally allow raw VNC ports (only if you want direct VNC clients)
pve-firewall allow port=5901 proto=tcp
pve-firewall allow port=5902 proto=tcp
pve-firewall allow port=5903 proto=tcp

pve-firewall restart
```

**GUI method:** Datacenter → Node → Firewall → Rules → add inbound ACCEPT rules for the specific ports and Source `192.168.0.0/24` (or your network). This persists.

**Security note:** Do not open VNC/websockify to the entire internet. Restrict source IPs to your network.

---

## 7) Troubleshooting (fast checks)

* Is websockify listening?

  ```bash
  ss -tlnp | grep 6080
  ```
* Can the host serve the page?

  ```bash
  curl -I http://<HOST_IP>:6080/vnc.html
  ```
* From client browser: if the page loads but connection fails, open DevTools → Console to read WebSocket errors (common: Mixed Content or connection refused).
* Is VM VNC backend listening?

  ```bash
  ss -tlnp | grep 5901
  ```
* Is Proxmox firewall blocking?

  ```bash
  pve-firewall status
  # temporarily stop to test (remember to restart after test)
  pve-firewall stop
  ```
* Capture packets while testing (advanced):

  ```bash
  tcpdump -n -i vmbr0 port 6080
  ```

---

## 8) Helpful command summary

```bash
# check listeners
ss -tlnp | egrep "6080|5901|5902"
# logs for background websockify
tail -f /var/log/websockify-6080.log
# manage systemd
systemctl enable --now novnc-100.service
systemctl status novnc-100.service
journalctl -u novnc-100.service -f
# set VNC password
qm monitor 100
set_password vnc <password> -d vnc
expire_password vnc never -d vnc
quit
# firewall
pve-firewall status
pve-firewall restart
```

---

## 9) Final notes & best practices

* Keep a simple one-to-one mapping: one web port ↔ one VM VNC port. Document the mappings in a text file for your classroom.
* Use `systemd` services for reliability and to auto-start on reboot.
* Keep VNC passwords and restrict firewall source networks.

---

