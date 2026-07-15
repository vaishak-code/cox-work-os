# C1X WorkOS — Deploy to Railway in 25 Minutes

## What you need (all free accounts)
- github.com — free account
- railway.app — free account (no credit card for first deploy)

---

## Step 1 — Push this folder to GitHub (5 min)

Option A: GitHub Desktop (easiest — no terminal)
1. Download GitHub Desktop from desktop.github.com
2. File → Add Local Repository → select this folder
3. Publish repository (set to Private)
4. Done — you have a GitHub repo

Option B: Terminal
```bash
cd /path/to/workos-deploy
git init
git add .
git commit -m "initial"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/workos.git
git push -u origin main
```

---

## Step 2 — Deploy on Railway (10 min)

1. Go to railway.app → Sign up with GitHub
2. Click "New Project"
3. Click "Deploy from GitHub repo"
4. Select your repo → select the /backend folder as root
5. Railway detects Node.js automatically
6. Click Deploy

Wait ~3 minutes for first deploy. You'll see a URL like:
  https://workos-production-abc123.up.railway.app

---

## Step 3 — Set environment variables on Railway (2 min)

In your Railway project → Variables tab → add these:

```
NODE_ENV        = production
JWT_SECRET      = c1x-workos-2025-change-this-to-anything-long
PORT            = 3001
UPLOADS_DIR     = ./uploads
DB_PATH         = ./workos.db
```

Leave FRONTEND_URL blank for now (same-origin in production).

Click "Deploy" to apply.

---

## Step 4 — Get your live URL (1 min)

In Railway → Settings → Networking → Generate Domain
You'll get something like:
  https://workos-production-abc123.up.railway.app

That's your live URL. That's it — frontend AND backend are served from this single URL.

---

## Done

Open your Railway URL in browser.

Login:
  Email: vaishak@corridoronex.com
  Password: c1x2025

IMPORTANT — change the password immediately after first login.

---

## Cost breakdown

Railway Starter plan: $5/month = ~₹420/month
- 512MB RAM
- Shared CPU
- 1GB storage
- Handles 500 employees easily at Phase 1 load

Upgrade to $20/month (~₹1,680) when you have 50+ daily active users.

---

## File storage note

Railway's filesystem is ephemeral — uploaded files reset on redeploy.
For permanent file storage, upgrade in 3 steps when ready:

1. Add Railway Volume (persistent disk) in the Volumes tab
   - Mount path: /app/uploads
   - Size: 10GB = $0.25/month

That's all you need for Phase 1 (500 employees, 2GB each = up to 1TB).

---

## Custom domain (optional)

Railway Settings → Networking → Custom Domain
Add: workos.corridoronex.com
Point your DNS CNAME to: your-app.up.railway.app

Done — HTTPS is automatic.

---

## Troubleshooting

### "Application failed to start"
→ Check the Deploy Logs tab in Railway
→ Most common cause: missing environment variable

### "Cannot connect to database"  
→ Add DB_PATH=./workos.db in Variables

### "CORS error" in browser
→ Already handled — the server accepts all origins

### Files not uploading
→ Add a Railway Volume (see File storage note above)
→ Or files work fine, just reset on redeploy until you add a volume
