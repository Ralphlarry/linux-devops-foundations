# Production Operations Drill — 6-Phase Server Health Check

## Overview

A structured production-readiness checklist executed on a live EC2 instance running Nginx. Covers the full ops workflow a DevOps engineer runs when taking ownership of a server: connectivity, service health, logs, resources, config integrity, and incident simulation with recovery.

---

## The 6 Phases

| Phase | Focus | Commands |
|-------|-------|----------|
| 1 | Server Access & Network | `ip a`, `ip route`, `host`, `ping`, `ss` |
| 2 | Service Health | `systemctl`, `ps aux`, `ss -lptn` |
| 3 | Logs & Request Trace | `curl`, `tail`, `journalctl` |
| 4 | System Resource Health | `uptime`, `free`, `df`, `du` |
| 5 | Config & Content Integrity | `ls -lah`, `grep`, `nginx -t` |
| 6 | Incident Simulation & Recovery | Break config → fix → verify |

---

## Phase 1 — Server Access & Network

```bash
# Confirm network interfaces and IP assignment
ip a

# Confirm default route and gateway
ip route

# DNS resolution check
host pravinmishra.com

# Connectivity test — 4 packets, note latency and packet loss
ping -c 4 thecloudadvisory.com

# List all listening ports (TCP + UDP)
sudo ss -tulpn
```

> **What to look for:** Active interface, valid default route, DNS resolution, 0% packet loss, ports 22 and 80 listening.

---

## Phase 2 — Service Health (systemd)

```bash
# Full Nginx service status
sudo systemctl status nginx --no-pager

# Confirm Nginx starts on boot
sudo systemctl is-enabled nginx

# Validate Nginx configuration syntax
sudo nginx -t

# Confirm master and worker processes are running
ps aux | grep -E "nginx: master|nginx: worker" | grep -v grep

# Confirm Nginx is listening on port 80
sudo ss -lptn 'sport = :80'
```

> **What to look for:** `active (running)`, `enabled`, `syntax is ok`, master + worker processes present.

---

## Phase 3 — Logs & Request Trace

```bash
# Confirm app is responding and serving correct content
curl -s http://<SERVER_IP> > /dev/null

# Check HTTP response headers
curl -I http://<SERVER_IP>

# Last 30 access log entries
sudo tail -n 30 /var/log/nginx/access.log

# Last 30 error log entries — should be clean
sudo tail -n 30 /var/log/nginx/error.log

# Recent systemd journal for Nginx
sudo journalctl -u nginx --no-pager -n 50
```

> **What to look for:** `200 OK`, no error log entries, no repeated restart failures in journal.

---

## Phase 4 — System Resource Health

```bash
# System uptime and load average
uptime

# Memory usage — check available and swap status
free -h

# Disk usage per mount
df -h

# Largest directories under /var
sudo du -sh /var/* | sort -h
```

> **Red flags:** Load average > number of CPUs, swap = 0 on a busy server, disk > 80% used.

---

## Phase 5 — Config & Content Integrity

```bash
# Verify web root contents and ownership
ls -lah /var/www/html | head -n 20

# Confirm SPA routing is configured correctly
grep -n "try_files" /etc/nginx/sites-available/default
```

> **What to look for:** `index.html` present, owned by `www-data`, `try_files $uri $uri/ /index.html` on correct line.

---

## Phase 6 — Incident Simulation & Recovery

### Scenario A: Bad Config Deployed

```bash
# 1. Break the config deliberately
sudo sed -i 's/try_files/try_file/' /etc/nginx/sites-available/default

# 2. Attempt reload — it will fail
sudo nginx -t

# 3. Fix the config
sudo sed -i 's/try_file /try_files /' /etc/nginx/sites-available/default

# 4. Verify fix
sudo nginx -t

# 5. Reload safely
sudo systemctl reload nginx

# 6. Confirm recovery
curl -I http://<SERVER_IP>
```

### Scenario B: Web Content Missing

```bash
# 1. Simulate missing content
sudo rm -rf /var/www/html/*

# 2. Confirm breakage
curl -I http://<SERVER_IP>   # Expect 404

# 3. Restore content
sudo cp -r ~/my-react-app/build/* /var/www/html/

# 4. Confirm recovery
curl -I http://<SERVER_IP>   # Expect 200
```

---

## ⚠️ Corrections & Notes

| Error in original work | Correct form | Why it matters |
|------------------------|-------------|----------------|
| `sudo ss tulpen` | `sudo ss -tulpn` | Missing `-` flag prefix. `tulpen` without `-` is treated as a filter expression, not flags. Correct flags: `-t` TCP, `-u` UDP, `-l` listening, `-p` process, `-n` numeric ports. |
| `Ping -c 4 ...` | `ping -c 4 ...` | Capital `P` — command not found on Linux. |
| `Systemctl status nginx –no-pager` | `systemctl status nginx --no-pager` | Em-dash (`–`) vs double hyphen (`--`). The em-dash is rejected silently. |
| `Curl -s http://... /dev/null` | `curl -s http://... > /dev/null` | `/dev/null` without `>` is passed as a second URL argument. The redirect operator `>` is required. |

---

## Key Learnings

- Production checks follow a dependency order: network → service → logs → resources → config → simulation
- `sudo nginx -t` is the most important command before any Nginx change — it prevents outages
- Swap disabled (`Swap: 0`) is a risk — any sudden memory spike has no safety net
- Disk > 80% full will crash Nginx log writes and potentially the entire service
- `journalctl -u nginx` reveals historical errors that `status` hides — always check it during incident investigation
