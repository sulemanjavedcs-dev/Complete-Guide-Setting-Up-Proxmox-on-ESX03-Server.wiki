You need to **remove them from full admin** (`sudo` group) and give them a **custom limited role** that only allows installing software and updating packages.

Here is the exact setup:

---

### Step 1: Create a restricted group

```bash
sudo groupadd softinstall
```

---

### Step 2: Remove users from full admin

Replace `user1`, `user2` with their actual usernames:

```bash
sudo gpasswd -d user1 sudo
sudo gpasswd -d user2 sudo
# Repeat for every user you want to restrict
```

---

### Step 3: Add them to the restricted group

```bash
sudo usermod -aG softinstall user1
sudo usermod -aG softinstall user2
# Repeat for every user
```

---

### Step 4: Allow only `apt` and downloads via `sudoers`

Create a dedicated sudoers file:

```bash
sudo visudo -f /etc/sudoers.d/softinstall
```

Paste this exact content:

```sudoers
# Allow softinstall group to run apt and download tools without password
%softinstall ALL=(ALL) NOPASSWD: /usr/bin/apt, /usr/bin/apt-get, /usr/bin/curl, /usr/bin/wget
```

Save and exit (`Ctrl+O`, `Enter`, `Ctrl+X`).

Check the file is valid:

```bash
sudo visudo -c
```

---

### Step 5: Apply the changes

Users must **log out and log back in** (or reboot) for the new group permissions to take effect.

---

### What they can and cannot do now

| Can do | Cannot do |
|--------|-----------|
| `sudo apt update` | `sudo systemctl stop xrdp` |
| `sudo apt install <package>` | `sudo useradd` / `sudo passwd` |
| `sudo apt upgrade` | `sudo rm -rf /important` |
| `sudo curl -o /usr/local/bin/...` | Edit system configs |
| `sudo wget ...` | Full admin access |

---

### Important: `curl` and `wget` usually don't need `sudo`

If they are just downloading files to their own folders, they should **not** use `sudo`:

```bash
# Good - saves to their own home, no sudo needed
curl -O https://example.com/tool.tar.gz
wget https://example.com/tool.tar.gz

# Only use sudo if they MUST save to a system folder like /usr/local/bin
sudo curl -o /usr/local/bin/tool https://example.com/tool
```

---

### Bonus: Developer tools without `sudo`

Tell your users to install language tools in their own space so they never need to bother you:

```bash
# Python - use venv, never sudo pip
python3 -m venv ~/myenv
source ~/myenv/bin/activate
pip install toolname

# Node.js - use npx or local install
npm install -g toolname   # Only if you allowed npm in sudoers, otherwise:
npm install toolname      # Local to project
npx toolname              # Run without installing
```

---

**Run the commands above, have your users log out and back in, and they will be able to self-service install software without having full admin rights.**