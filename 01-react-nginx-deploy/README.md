# Deploy a React App on Ubuntu EC2 with Nginx

## Overview

Provision an AWS EC2 Ubuntu instance, deploy a React application as a production build, and serve it via Nginx. Validates the full path from cloud VM to live URL.

## Architecture

```
Internet
    │
    ▼
EC2 Public IP :80
    │
    ▼
Nginx (reverse proxy / static file server)
    │
    ▼
/var/www/html  (React production build)
```

## Prerequisites

- AWS account with EC2 access
- SSH key pair (.pem file)
- A React application repository (or use [pravinmishraaws/my-react-app](https://github.com/pravinmishraaws/my-react-app))

---

## Step-by-Step Deployment

### 1. Launch EC2 Instance

- AMI: Ubuntu 20.04 LTS
- Instance type: t2.micro (free tier)
- Security group inbound rules:
  - Port 22 (SSH) — your IP only
  - Port 80 (HTTP) — 0.0.0.0/0

### 2. Connect via SSH

```bash
ssh -i your-key.pem ubuntu@<EC2_PUBLIC_IP>
```

### 3. Update the system

```bash
sudo apt update && sudo apt upgrade -y
```

### 4. Install Node.js, npm, and Git

```bash
sudo apt install -y nodejs npm git
node -v
npm -v
git --version
```

### 5. Install and start Nginx

```bash
sudo apt install -y nginx
sudo systemctl enable nginx
sudo systemctl start nginx
sudo systemctl status nginx --no-pager
```

### 6. Clone and build the React app

```bash
cd ~
git clone https://github.com/pravinmishraaws/my-react-app.git
cd my-react-app
npm install
npm run build
```

### 7. Deploy the build to Nginx web root

```bash
sudo rm -rf /var/www/html/*
sudo cp -r build/* /var/www/html/
```

### 8. Configure Nginx for SPA routing

```bash
sudo nano /etc/nginx/sites-available/default
```

Ensure the `location /` block contains:

```nginx
location / {
    root /var/www/html;
    index index.html;
    try_files $uri $uri/ /index.html;
}
```

### 9. Validate and reload Nginx

```bash
sudo nginx -t
sudo systemctl reload nginx
```

### 10. Verify the deployment

```bash
curl -I http://<EC2_PUBLIC_IP>
```

Expected: `HTTP/1.1 200 OK`

Open `http://<EC2_PUBLIC_IP>` in your browser — the React app should load.

---

## ⚠️ Corrections & Notes

| Error in original work | Correct form | Why it matters |
|------------------------|-------------|----------------|
| `Sudo apt install nginx` | `sudo apt install nginx` | Linux commands are case-sensitive. A capital `S` causes "command not found". |
| `Systemctl status nginx –no-pager` | `systemctl status nginx --no-pager` | Word processors auto-replace `--` with an em-dash (`–`). Nginx rejects the flag silently. Always use double hyphens in terminal. |
| `Curl -I http://... /dev/null` | `curl -I http://... > /dev/null` | Without `>`, `/dev/null` is treated as a URL argument, not a redirect. The command fails or produces unexpected output. |

---

## Key Learnings

- `try_files $uri $uri/ /index.html` is required for React Router — without it, refreshing a sub-route returns 404
- Nginx must be reloaded (not just restarted) after config changes: `sudo systemctl reload nginx`
- React's production build (`npm run build`) outputs to `build/` — always deploy from this directory, never from `src/`
- `sudo nginx -t` must pass before any reload — deploying a broken config causes immediate downtime
