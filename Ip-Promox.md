Based on the data you provided from your laptop, here is exactly how to configure your Proxmox server.

**The likely reason it failed before:**
Your network uses a very unusual Subnet Mask (`255.248.0.0`). In Proxmox notation, this is a **`/13`** network.
If you tried to use the standard `/24` (which acts like a small local street), your server would not be able to "see" the Gateway `1.0.0.1` (which is on the main highway far away). You must use `/13` to let them talk.

### The Numbers You Need

  * **IP Address:** `1.1.32.50` (I chose `.50` to avoid conflict with your laptop at `.2`. You can pick another number like `.10` or `.51`, as long as it is free).
  * **CIDR/Netmask:** `/13`
  * **Gateway:** `1.0.0.1`
  * **DNS:** `8.8.8.8` (Google) or `1.1.1.1` (Cloudflare).

-----

### Step-by-Step Configuration (CLI Method)

Since your server cannot connect to the internet, it is best to do this directly on the server console (plug a monitor and keyboard into the Proxmox server).

**1. Find your new Interface Name**
Type this command to see your network ports:

```bash
ip a
```

Look for the interface that says `<BROADCAST,MULTICAST>` but does **not** have an IP assigned yet. It will be named something like `eno2`, `enp3s0`, or `eth1`. Let's assume it is **`eno2`** for this guide.

**2. Edit the Network File**
Open the configuration file:

```bash
nano /etc/network/interfaces
```

**3. Modify the File**
You need to do two things:

1.  **Remove** the `gateway` from your old offline interface (`vmbr0`).
2.  **Add** the new config for the internet interface (create a new bridge `vmbr1`).

Make your file look like this (replace `eno2` with your actual interface name):

```auto
auto lo
iface lo inet loopback

# --- OLD LOCAL NETWORK (No Internet) ---
auto vmbr0
iface vmbr0 inet static
    address 192.168.1.10/24  <-- Your existing local IP
    # gateway 192.168.1.1    <-- DELETE OR COMMENT OUT THIS LINE!
    bridge-ports nic1        <-- Your local cable port
    bridge-stp off
    bridge-fd 0

# --- NEW INTERNET NETWORK ---
auto vmbr1
iface vmbr1 inet static
    address 1.1.32.50/13    <-- New IP. NOTICE THE /13 !!
    gateway 1.0.0.1         <-- The Gateway from your laptop data
    bridge-ports nic2        <-- The port connected to the new router
    bridge-stp off
    bridge-fd 0
```

*Note: Make sure `vmbr0` does NOT have a gateway line, and `vmbr1` DOES.*

**4. Save and Exit**

  * Press `Ctrl + O` then `Enter` (to save).
  * Press `Ctrl + X` (to exit).

**5. Update DNS**
Now tell Proxmox how to find website names.

```bash
nano /etc/resolv.conf
```

Change the content to:

```auto
nameserver 8.8.8.8
nameserver 1.1.1.1
```

Save and exit (`Ctrl+O`, `Enter`, `Ctrl+X`).

**6. Apply Changes**
Reload the network settings:

```bash
ifreload -a
```

*(If that command is not found, use `systemctl restart networking`)*

### Verification

Test the connection with these commands:

1.  **Ping the Gateway:** `ping 1.0.0.1` (Should say "64 bytes from...")
2.  **Ping Google:** `ping 8.8.8.8` (Should work)
3.  **Ping a Website:** `ping google.com` (Should work)

If `ping 10.0.0.1` fails, check if you plugged the cable into the correct port (swap `eno1` and `eno2` in the config if you aren't sure which cable is which).