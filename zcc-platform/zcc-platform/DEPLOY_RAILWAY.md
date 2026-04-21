# Deploying ZCC Platform to Railway

Step-by-step guide. Includes fixes for the "Error creating build plan with Railpack" issue.

---

## ⚠️ Why the build was failing

Railpack (Railway's auto-build system) scans your **repository root** for files that indicate the language/framework. If your `requirements.txt` isn't at the root — for example, if you uploaded the whole `zcc-platform/` folder as a subfolder — Railpack sees nothing and errors out.

This project now includes three files that guarantee Railway knows what to do:

- `requirements.txt` → tells Railpack "this is Python"
- `Procfile` → tells Railway how to start the app (`gunicorn run:app`)
- `railway.json` → pins the builder and start command explicitly
- `.python-version` → pins Python to 3.11
- `Dockerfile` → fallback, works even if Railpack fails completely

---

## ✅ Deployment Steps

### 1. Push the project to GitHub (CRITICAL: files must be at repo root)

```bash
# Inside the zcc-platform folder
cd zcc-platform

git init
git add .
git commit -m "ZCC Event Platform - Pilot"

# Create an empty repo on GitHub first, then:
git remote add origin https://github.com/YOUR_USERNAME/zcc-platform.git
git branch -M main
git push -u origin main
```

**Verify** on GitHub that `requirements.txt` and `run.py` appear at the **top level** of the repo, NOT inside a subfolder.

If your repo looks like this, it will fail:
```
zcc-platform/
  zcc-platform/       ← nested! BAD
    requirements.txt
    run.py
```

It should look like this:
```
zcc-platform/
  requirements.txt    ← at root. GOOD
  run.py
  backend/
  static/
```

### 2. Create a Railway project

1. Go to [railway.app](https://railway.app) → **New Project**
2. Choose **Deploy from GitHub repo**
3. Select your `zcc-platform` repo
4. Railway will immediately start building

### 3. Set environment variables

Click your service → **Variables** tab → **New Variable**. Add these:

| Variable | Value |
|----------|-------|
| `ZCC_SECRET_KEY` | *(random 64-char hex string — generate below)* |
| `ZCC_ADMIN_PASSWORD` | *(your admin password, NOT zcc2025)* |
| `ZCC_OPERATOR_PASSWORD` | *(your operator password)* |
| `ZCC_HTTPS` | `1` |
| `PORT` | *(leave blank — Railway sets this automatically)* |

**Generate a secret key** (run locally):
```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

### 4. Add a persistent volume (for SQLite database)

Without this, every redeploy **wipes your database**.

1. Your service → **Settings** tab → **Volumes**
2. **New Volume**
3. Mount path: `/data`
4. Now add one more env var:
   - `ZCC_DB_PATH` = `/data/zcc.db`

### 5. Deploy

Railway will redeploy automatically when you add the volume. Watch the **Deployments** tab for the build log. You should see:

```
↳ Detected Python
↳ Using pip
Packages
─────────
python │ 3.11.x │ .python-version
Steps
─────
▸ install
$ pip install -r requirements.txt
Deploy
──────
$ gunicorn run:app --bind 0.0.0.0:$PORT ...
```

### 6. Get your URL

Service → **Settings** → **Networking** → **Generate Domain**.
You'll get something like `zcc-platform-production.up.railway.app`.

---

## 🧪 Verify it's running

Open in browser:
- `https://your-app.up.railway.app/` → registration form
- `https://your-app.up.railway.app/admin` → admin login
- `https://your-app.up.railway.app/api/health` → should return `{"status": "ok", ...}`

---

## 🆘 If Railpack STILL fails

Force Railway to use the `Dockerfile` instead:

1. Service → **Settings** → **Build**
2. **Builder**: change from `RAILPACK` to `DOCKERFILE`
3. Redeploy

The `Dockerfile` in this repo is guaranteed to work — it's explicit about every step.

---

## 🧰 Other common failures

| Error | Fix |
|-------|-----|
| `Error creating build plan` | Files not at repo root — see Step 1 above |
| `ModuleNotFoundError: No module named 'flask'` | `requirements.txt` not found — check it's at repo root |
| `gunicorn: command not found` | `gunicorn` missing from `requirements.txt` — should be there |
| `Application failed to respond` | Your app isn't binding to `$PORT` — `run.py` handles this if you use gunicorn |
| Database resets on every deploy | You didn't add a volume — see Step 4 |
| `502 Bad Gateway` | Check **Deploy logs** — usually a Python error at startup |

---

## 💰 Costs

Railway's free tier = $5/month of credit. A pilot (low traffic, one small service, SQLite) costs roughly **$2–4/month**, so you stay within the free tier.

If you exceed it, you pay only for what you use (metered per second of RAM/CPU).
