```markdown
# Exposing a Local Service on Port 3000 in Google Cloud

If your web service (e.g., a dev server running on port 3000) is **not accessible from the internet** despite having a firewall rule, follow these steps:

---

## 1. Ensure the Application Listens on `0.0.0.0` (Not `127.0.0.1`)

By default, many development servers bind only to `127.0.0.1`, which blocks external traffic.

✅ **Check current binding**:
```bash
ss -tuln | grep 3000
```

- ❌ **Bad**: `127.0.0.1:3000` → only localhost  
- ✅ **Good**: `0.0.0.0:3000` → all network interfaces

🔧 **Fix**: Configure your app to listen on `0.0.0.0`:

| Framework      | Command / Code Snippet                                  |
|----------------|----------------------------------------------------------|
| **Node.js**    | `app.listen(3000, '0.0.0.0')`                           |
| **Flask (Python)** | `app.run(host='0.0.0.0', port=3000)`                |
| **Vite**       | `vite --host 0.0.0.0`                                   |
| **Next.js**    | `next dev --hostname 0.0.0.0`                           |

> 💡 Many dev servers disable external access by default for security—explicitly bind to `0.0.0.0` when exposing externally.

---

## 2. Add a Network Tag to Your Instance

```bash
gcloud compute instances add-tags engg-dev-buildserver \
  --tags=allow-3000 \
  --zone=us-central1-a
```

---

## 3. Create a Firewall Rule for Port 3000

```bash
gcloud compute firewall-rules create allow-3000 \
  --allow tcp:3000 \
  --source-ranges=0.0.0.0/0 \
  --target-tags=allow-3000 \
  --direction=INGRESS \
  --network=default
```

> 🔐 **Security tip**: In non-development environments, restrict `--source-ranges` to specific IPs (e.g., `203.0.113.5/32`) instead of `0.0.0.0/0`.

---

## 4. Verify Configuration

- **Confirm the tag is applied**:
  ```bash
  gcloud compute instances describe engg-dev-buildserver \
    --zone=us-central1-a \
    --format="value(tags.items)"
  ```

- **Access the service** in your browser:
  ```
  http://<EXTERNAL_IP>:3000
  ```

  Get the external IP with:
  ```bash
  gcloud compute instances describe engg-dev-buildserver \
    --zone=us-central1-a \
    --format='value(networkInterfaces[0].accessConfigs[0].natIP)'
  ```

---

## 5. (Optional) Enable HTTPS on Port 443

To serve traffic over HTTPS:

- Add the `http-server` tag to your instance:
  ```bash
  gcloud compute instances add-tags engg-dev-buildserver \
    --tags=http-server \
    --zone=us-central1-a
  ```

- Google Cloud’s default `allow-https` firewall rule already permits port 443 for instances tagged with `http-server`.

---

> ✅ **Summary**:  
> Internet accessibility requires **(1)** app bound to `0.0.0.0`, **(2)** correct firewall rule, and **(3)** matching network tag on the VM.
```

# Google Cloud Firewall & Project Configuration Notes

## 🔧 Project Configuration Warning

When setting the active Google Cloud project:

```bash
gcloud config set project reliable-osprey-465216-f8
```

You may see this warning:

> **WARNING**: Your active project does not match the quota project in your local Application Default Credentials (ADC) file. This might result in unexpected quota issues.

### Why it matters:
- The **active project** (`gcloud config`) controls CLI defaults.
- The **quota project** (in `~/.config/gcloud/application_default_credentials.json`) determines which project is billed/enforced for API quota when using ADC (e.g., in scripts or client libraries).
- A mismatch can cause unexpected quota limits or billing attribution.

### How to fix:
#### Option 1: Re-authenticate ADC with the correct project
```bash
gcloud auth application-default login --project=reliable-osprey-465216-f8
```

#### Option 2: Set a global quota project (without regenerating ADC)
```bash
gcloud config set billing/quota_project reliable-osprey-465216-f8
```

> ✅ Use this if you want all ADC-based tools to use a specific billing/quota project regardless of the active `gcloud` project.

---

## 🔥 Checking Firewall Rules for Ports 3000 and HTTPS (443)

### List all firewall rules
```bash
gcloud compute firewall-rules list --format="table(name, network, direction, allowed, sourceRanges, targetTags)"
```

### Check specifically for port 3000
```bash
gcloud compute firewall-rules list --filter="allowed~'3000'" \
  --format="table(name, allowed, sourceRanges, direction)"
```

### Check specifically for HTTPS (port 443)
```bash
gcloud compute firewall-rules list --filter="allowed~'443'" \
  --format="table(name, allowed, sourceRanges, direction)"
```

### Key things to verify:
- Rule direction is **INGRESS**.
- Protocol includes `tcp:3000` or `tcp:443`.
- `sourceRanges` includes your required CIDR (e.g., `0.0.0.0/0` for public access).
- `targetTags` or `targetServiceAccounts` match your VM instances (if used).

---

## ➕ Creating a Firewall Rule (if needed)

### Example: Allow port 3000
```bash
gcloud compute firewall-rules create allow-port-3000 \
  --allow tcp:3000 \
  --direction=INGRESS \
  --source-ranges=0.0.0.0/0 \
  --target-tags=web-server  # optional but recommended for security
```

> ⚠️ **Security Note**: Avoid using `0.0.0.0/0` for non-public services. Restrict to trusted IPs or VPC ranges when possible.

HTTPS (port 443) is typically already open in environments serving public web traffic, but always verify.

---

## Reserve Static IP and attach it to Gitlab server
```bash
# 1. Reserve static IP (if not done)
gcloud compute addresses create gitlab-static-ip --region=us-central1

# 2. Get the assigned IP
STATIC_IP=$(gcloud compute addresses describe gitlab-static-ip --region=us-central1 --format='value(address)')
echo "Static IP: $STATIC_IP"

# 3. Stop VM (required if currently has an external IP)
gcloud compute instances stop gitlab-instance --zone=us-central1-a

# 4. Remove old access config
gcloud compute instances delete-access-config gitlab-instance \
    --access-config-name "external-nat" \
    --zone=us-central1-a

# 5. Attach static IP
gcloud compute instances add-access-config gitlab-instance \
    --access-config-name "external-nat" \
    --address="$STATIC_IP" \
    --zone=us-central1-a

# 6. Start VM
gcloud compute instances start gitlab-instance --zone=us-central1-a
```