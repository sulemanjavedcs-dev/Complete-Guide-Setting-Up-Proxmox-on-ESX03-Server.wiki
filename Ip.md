Excellent! This tells us exactly what's happening:

- ✅ **8.8.8.8:53** is **OPEN** (Google DNS is accessible)
- ✅ **192.168.2.43:53** is **OPEN** (Your IT DNS server is accessible)
- ❌ **10.0.0.1:53** is **REFUSED** (Gateway doesn't provide DNS)

The "inverse host lookup failed" messages are normal - that's just `nc` trying to do a reverse DNS lookup, which fails because... well, DNS isn't working yet!

## The Solution:

The DNS servers ARE reachable, but something is preventing DNS resolution. This is likely a **resolvconf** or **systemd-resolved** issue.

### Fix Method 1: Direct resolv.conf (Immediate Fix)

```bash
# Make resolv.conf immutable so nothing overwrites it
chattr -i /etc/resolv.conf
cat > /etc/resolv.conf << 'EOF'
nameserver 8.8.8.8
nameserver 192.168.2.43
nameserver 8.8.4.4
EOF
chattr +i /etc/resolv.conf

# Test immediately
ping -c 4 google.com
```


### Fix Method 2: Update /etc/network/interfaces and restart properly

Edit your interfaces file and ensure DNS is configured:

```bash
nano /etc/network/interfaces
```

Make sure vmbr1 has:
```bash
auto vmbr1
iface vmbr1 inet static
    address 10.1.32.3/13
    gateway 10.0.0.1
    bridge-ports nic1
    bridge-stp off
    bridge-fd 0
    dns-nameservers 8.8.8.8 192.168.2.43
```

Then:
```bash
# Install resolvconf if not present
apt install resolvconf -y

# Restart everything
systemctl restart resolvconf
systemctl restart networking

# Test
ping -c 4 google.com
```

Try **Fix Method 1** first (the immutable resolv.conf) - it's the quickest and should work immediately.

For VMs using vmbr1 (internet network):

IP: 10.1.32.x (choose any available IP, like 10.1.32.10, 10.1.32.11, etc.)
Subnet: 255.248.0.0 (/13)
Gateway: 10.0.0.1
DNS: 8.8.8.8, 192.168.2.43