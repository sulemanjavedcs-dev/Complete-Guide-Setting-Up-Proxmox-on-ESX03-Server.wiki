# Omniverse Nucleus Enterprise: Server Setup & Workstation Connection Guide

This documentation provides the technical steps for configuring an **NVIDIA Omniverse Nucleus Server** and connecting remote workstations within a local network.

---

## 1. Network & Environment Overview

* **Nucleus Server IP:** `10.43.10.35`
* **Workstation IP:** `10.1.32.5`
* **Stack Path:** `/opt/ove/base_stack/`
* **Primary Configuration File:** `nucleus-stack.env`

---

## 2. Server Configuration & Firewall

### 2.1 Verify Service Status

Ensure the Nucleus stack is active by running the following on the server:

```bash
cd /opt/ove/base_stack/
sudo docker ps | grep nucleus

```

### 2.2 Required Network Ports

The following ports must be open on the server firewall to allow workstation communication.

* **Port 8080 (Navigator):** Web browser UI for file management.
* **Port 3100 (Auth):** User authentication service UI.
* **Port 3009 (API):** Primary Workstation-to-Server communication.
* **Port 3333 (Discovery):** Service discovery for apps.
* **Port 3400 (Search):** Asset search functionality.
* **Port 3030 (LFT):** Large File Transfer (speed optimization).

**Enable ports via UFW:**

```bash
sudo ufw allow 8080,3100,3009,3333,3400,3030/tcp

```

---

## 3. Credential Management

### 3.1 Retrieve Admin Password

Retrieve the administrator password from the environment file:

```bash
grep "SECURITY_ADMIN_PASSWORD" /opt/ove/base_stack/nucleus-stack.env

```

*Note: The default username is **admin**.*

### 3.2 Add Team Users (Auth UI)

1. Navigate to `http://10.43.10.35:3100/ui` in a web browser.
2. Login using the **admin** credentials.
3. Click the **Users** tab on the left sidebar.
4. Click **(+) Add User**, enter details, and set a password.

---

## 4. Workstation Connection (Launcher)

### 4.1 Link Server to Workstation

1. Open **Omniverse Launcher** on the workstation laptop.
2. Select the **Nucleus** tab at the top.
3. Click **(+) Connect to a Server**.
4. Enter the Server Address: `10.43.10.35`.
5. When the browser redirects to a login page, enter the assigned Nucleus credentials.

### 4.2 Accessing Content in Apps

1. Open an application (e.g., **USD Composer**).
2. Open the **Content Browser** panel.
3. Select `Omniverse` > `10.43.10.35`.
4. Navigate to the desired project folder.

---

## 5. Permissions & Collaboration

### 5.1 Setting Folder Permissions

1. Open **Navigator** at `http://10.43.10.35:8080`.
2. Right-click any folder (e.g., `/Projects`).
3. Select **Permissions**.
4. Add a specific user and assign **Read**, **Write**, or **Admin** rights.

---

## 6. Troubleshooting

* **Issue: Blank White Screen**
* **Cause:** Port 3100 (Auth) is blocked.
* **Solution:** Verify `sudo ufw status` shows 3100/tcp is ALLOWED.


* **Issue: Connection Refused**
* **Cause:** IP/Hostname Mismatch in configuration.
* **Solution:** Ensure `MASTER_IP` in `nucleus-stack.env` is set to `10.43.10.35`.


* **Issue: Authentication Loop**
* **Cause:** Mixed Content or SSL error.
* **Solution:** Explicitly use `http://` instead of `https://`.


* **Issue: Destination Unreachable**
* **Cause:** Routing or Subnet Issue.
* **Solution:** Confirm workstation can ping `10.43.10.35`; check for hardware firewalls.