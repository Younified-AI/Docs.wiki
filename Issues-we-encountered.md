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