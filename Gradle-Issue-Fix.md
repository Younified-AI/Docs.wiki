```markdown
# 🛠️ Troubleshooting Guide: Gradle Build Failure Due to DNS Resolution in Ubuntu VM (GCP)

> **Applies to**: Ubuntu VMs on Google Cloud Platform (or any minimal Linux image) where Gradle builds fail with daemon errors, and standard networking tools (`ping`, `curl`, `apt`) cannot resolve hostnames — despite working internet connectivity.

---

## 🔴 Problem Statement

Running a Gradle build:
```bash
./run-dev.sh
```
fails with:
```
FAILURE: Build failed with an exception.
What went wrong:
The first result from the daemon was empty. The daemon process may have died or a non-daemon process is reusing the same port.
```

Simultaneously:
```bash
ping google.com                 # → Temporary failure in name resolution
curl ifconfig.me                # → Could not resolve host
sudo apt update                 # → Fails to resolve archive.ubuntu.com
```

But:
```bash
ping 8.8.8.8                    # ✅ Works → Network connectivity is fine
resolvectl query google.com     # ✅ Returns IPs → systemd-resolved is functional
```

This indicates a **system-level DNS resolution failure for standard applications**, even though the DNS resolver (`systemd-resolved`) is working.

---

## 🔍 Root Cause

In minimal Ubuntu installations (common in GCP, Docker, or cloud images), the package **`libnss-resolve` is not installed by default**.

- The `/etc/nsswitch.conf` file includes:
  ```conf
  hosts: files resolve [!UNAVAIL=return] dns
  ```
  This tells glibc to use `systemd-resolved` via the `resolve` NSS module.
- **However**, without `libnss-resolve`, the `resolve` entry is **ignored**.
- As a result, tools fall back to reading `/etc/resolv.conf`, which contains:
  ```conf
  nameserver 127.0.0.53
  ```
  But `127.0.0.53` is a **stub resolver** — it only works when `libnss-resolve` is present to forward requests over D-Bus to `systemd-resolved`.
- Without it, **raw DNS queries to `127.0.0.53` fail**, causing all name resolution to break.

> 💡 `resolvectl query` works because it bypasses glibc and talks directly to `systemd-resolved` over D-Bus.

---

## ✅ Solution

### Step 1: Temporarily Use Public DNS (to enable `apt`)
```bash
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf
echo "nameserver 1.1.1.1" | sudo tee -a /etc/resolv.conf
```

### Step 2: Install the Missing NSS Module
```bash
sudo apt update
sudo apt install -y libnss-resolve
```

### Step 3: Restore Proper Integration with `systemd-resolved`
```bash
sudo ln -sf /run/systemd/resolve/stub-resolv.conf /etc/resolv.conf
```

> This ensures `/etc/resolv.conf` contains `nameserver 127.0.0.53` and works correctly with `libnss-resolve`.

### Step 4: Verify Full Functionality
```bash
ping -c 2 google.com            # ✅ Should work
curl -4 ifconfig.me             # ✅ Returns public IP (e.g., 34.27.119.191)
sudo apt update                 # ✅ Works
./run-dev.sh                    # ✅ Gradle builds succeed
```

---

## 🌐 GCP Networking Context

- Your VM is in **Google Cloud Platform** (`us-central1`), with internal domain `google.internal`.
- Public IP confirmed via `curl ifconfig.me`: `34.27.119.191`.
- **GCP allows all egress (outbound) traffic by default**, so no firewall rules were needed.
- If your organization enforces egress restrictions, ensure:
  ```bash
  gcloud compute firewall-rules create allow-egress-http-https \
    --direction=EGRESS \
    --rules=tcp:80,tcp:443 \
    --destination-ranges=0.0.0.0/0
  ```

---

## 📋 Key Takeaways

| Symptom | Likely Cause | Fix |
|--------|--------------|-----|
| `ping google.com` fails | Missing `libnss-resolve` | Install it |
| `apt` can’t resolve domains | Same as above | Temporarily use `8.8.8.8` in `/etc/resolv.conf` |
| Gradle Daemon crashes | Indirectly caused by DNS/JVM startup issues | Fixed once DNS works |
| `resolvectl query` works but `ping` doesn’t | glibc not integrated with `systemd-resolved` | Ensure `resolve` in `nsswitch.conf` + install `libnss-resolve` |

---

## 🧰 One-Liner Fix for New VMs

For any new Ubuntu VM in GCP or minimal cloud image:
```bash
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf && \
sudo apt update && sudo apt install -y libnss-resolve && \
sudo ln -sf /run/systemd/resolve/stub-resolv.conf /etc/resolv.conf
```

After this, all tools (`curl`, `apt`, `ping`, Gradle) will work as expected.

---

## 📚 References

- [Gradle Daemon Documentation](https://docs.gradle.org/8.14/userguide/gradle_daemon.html)
- [systemd-resolved Resolver Clients](https://systemd.io/WRITING_RESOLVER_CLIENTS)
- [systemd Network Configuration Managers](https://systemd.io/WRITING_NETWORK_CONFIGURATION_MANAGERS)
- [GCP Firewall Rules](https://cloud.google.com/vpc/docs/firewalls)

---

> ✅ **Final Note**: This issue is **not specific to Gradle** — it affects any application relying on standard DNS resolution. Fixing the NSS integration resolves all downstream problems.

---

# fix on localhosts

Here is a ready-to-share **Markdown file** summarizing the issue, root cause, and resolution for your team:

```markdown
# 🛠️ Gradle Daemon Failure on GCP Ubuntu VM – Root Cause & Fix

## 🔴 Problem
Running `./run-dev.sh` (which executes `gradle bootRun`) consistently failed with:
```

FAILURE: Build failed with an exception.
What went wrong:
A new daemon was started but could not be connected to.
...
The first result from the daemon was empty. The daemon process may have died or a non-daemon process is reusing the same port.
```

Even basic localhost TCP communication was broken:
```bash
echo hello | nc 127.0.0.1 5000  # → hung indefinitely
```

This prevented Gradle (and any localhost-based dev tool) from working.

---

## 🔍 Root Cause

Our custom **`nftables` NAT rules** were **intercepting loopback (`127.0.0.1`) traffic**, even though we had added `iifname "lo" return`.

However, due to:
- Prior broad DNAT rules (e.g., `tcp dport 2201 dnat to 10.128.0.101:22`)
- Lack of explicit interface scoping (`iifname "eth0"`)
- Possible stale kernel `conntrack` state

...the Linux **netfilter connection tracking (`nf_conntrack`)** subsystem became **corrupted**, breaking **all localhost TCP** — including Gradle daemon IPC sockets.

> 💡 **Key Insight**: Even with `iifname "lo" return`, if NAT rules were ever applied broadly, the kernel’s connection tracking can enter a bad state that **only a reboot clears reliably** on minimal cloud VMs.

---

## ✅ Solution

### Step 1: Reboot the VM
```bash
sudo reboot
```
This cleared:
- Stale `nf_conntrack` entries
- Kernel networking state
- Any residual NAT side effects

> ⏱️ Takes <30 seconds on GCP and is the most reliable fix for this class of issue.

### Step 2: Verify Loopback Works
After reboot, **before reapplying NAT rules**:
```bash
# Terminal 1
nc -4 -l 127.0.0.1 5000

# Terminal 2
echo "test" | nc -4 127.0.0.1 5000
```
✅ Confirmed: `test` appears instantly → loopback is functional.

### Step 3: Reapply NAT Rules Safely
Ensure **all DNAT rules are scoped to external interfaces only**:

```nft
table ip nat {
  chain prerouting {
    type nat hook prerouting priority dstnat; policy accept;
    iifname "lo" return
    iifname "eth0" tcp dport 2201 dnat to 10.128.0.101:22
    iifname "eth0" tcp dport 2202 dnat to 10.128.0.102:22
    # ... etc
  }
}
```

> 🔒 **Never apply DNAT without `iifname "eth0"` (or your real NIC)**.

### Step 4: (Optional) Install `conntrack` for Future Debugging
```bash
sudo apt update && sudo apt install -y conntrack
```
Allows flushing connection tracking without reboot:
```bash
sudo conntrack -F
```

### Step 5: Run Gradle Successfully
```bash
# Ensure clean state
gradle --stop

# Run (daemon now works, or use --no-daemon if preferred)
./run-dev.sh bootRun
```

---

## 📌 Key Takeaways

| Issue | Fix |
|------|-----|
| `nc 127.0.0.1` hangs | Caused by `nftables` + `conntrack` corruption |
| Gradle daemon fails | Side effect of broken localhost IPC |
| `--no-daemon` still forks daemon | JVM args mismatch → but irrelevant until loopback works |
| **Permanent prevention** | Always scope NAT rules to real interfaces + include `iifname "lo" return` |

---

## 📚 References
- [Gradle Daemon Docs](https://docs.gradle.org/8.14/userguide/gradle_daemon.html)
- [Gradle Troubleshooting: Network Connection](https://docs.gradle.org/8.14/userguide/troubleshooting.html#network_connection)
- [Gradle Help](https://help.gradle.org)
```