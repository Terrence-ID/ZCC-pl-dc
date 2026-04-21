# Deploying ZCC Platform to Render

Step-by-step guide. You'll have a live URL in ~5 minutes.

---

## Why Render (vs Railway / Cloudflare / Vercel)

- **Reads `requirements.txt` natively** — no Railpack confusion, no `npm run build` errors
- **Free tier: no credit card required** — 750 instance-hours/month is plenty for a pilot
- **Native Python + Flask + Gunicorn** support — the stack this app is built on
- **Auto-deploys on every `git push`** to your main branch
- **Free PostgreSQL database** available (1GB, but expires after 30 days — upgrade when ready)

The main trade-off: on the **free plan**, your service sleeps after 15 minutes of inactivity and takes ~30 seconds to wake up on the next request. Fine for a pilot. Upgrade to **Starter ($7/mo)** to stay always-on and get a persistent disk for SQLite.

---

## Two deployment paths

### Path A: Blueprint (faster — recommended)

This project includes a `render.yaml` file. Render reads it and auto-configures the service.

1. Go to [render.com](https://render.com) → Sign up (use GitHub)
2. Dashboard → **Blueprints** → **New Blueprint Instance**
3. Connect your GitHub repo (`zcc-data-capture`)
4. Render detects `render.yaml` and shows what it's about to create
5. When prompted, enter values for:
   - `ZCC_ADMIN_PASSWORD` (your own secure password, NOT `zcc2025`)
   - `ZCC_OPERATOR_PASSWORD` (different password)
6. Click **Apply**

Render builds and deploys automatically. URL like `https://zcc-platform.onrender.com` in ~3 minutes.

### Path B: Manual setup (more clicks, same result)

If Blueprints don't work or you prefer manual control:

1. Dashboard → **New +** → **Web Service**
2. Connect GitHub → pick your repo
3. Fill in:

| Field | Value |
|-------|-------|
| **Name** | `zcc-platform` |
| **Region** | Frankfurt *(closest to South Africa)* or Oregon |
| **Branch** | `main` |
| **Runtime** | Python 3 |
| **Build Command** | `pip install -r requirements.txt` |
| **Start Command** | `gunicorn run:app --bind 0.0.0.0:$PORT --workers 2 --timeout 60 --access-logfile -` |
| **Plan** | Free (or Starter $7/mo for persistence) |

4. Scroll to **Advanced** → **Environment Variables** → add:

| Key | Value |
|-----|-------|
| `PYTHON_VERSION` | `3.11.9` |
| `ZCC_SECRET_KEY` | *(click "Generate" for random 64-char hex)* |
| `ZCC_ADMIN_PASSWORD` | *your strong admin password* |
| `ZCC_OPERATOR_PASSWORD` | *your operator password* |
| `ZCC_HTTPS` | `1` |
| `ZCC_DEBUG` | `0` |

5. **Health Check Path**: `/api/health`
6. Click **Create Web Service**

---

## Make data persist (Starter plan only — $7/mo)

⚠️ **Important:** On the free plan, the SQLite database is **wiped on every deploy** because free tier has no persistent disk.

For real pilot usage with actual members, upgrade to Starter and add a disk:

1. Service → **Settings** → **Disks** → **Add Disk**
2. **Name**: `zcc-data`
3. **Mount Path**: `/data`
4. **Size**: 1 GB
5. Then add env var: `ZCC_DB_PATH` = `/data/zcc.db`

Redeploy. The SQLite database now lives on the mounted disk and survives restarts/deploys.

### Free alternative: switch to Render's free PostgreSQL

If $7/mo isn't in budget yet:

1. Dashboard → **New +** → **PostgreSQL** (free tier)
2. Wait for provisioning (~1 minute)
3. Copy the **Internal Database URL**
4. Add it to your web service env vars: `DATABASE_URL` = *(paste)*
5. Modify `backend/database.py` to use PostgreSQL instead of SQLite

The code change is non-trivial — I can generate a Postgres-compatible version of `database.py` if you go this route. Just ask.

⚠️ Render's free Postgres **expires after 30 days**. Set a calendar reminder.

---

## After deploying

Your live URL will look like: `https://zcc-platform-xxxx.onrender.com`

Check it works:
- `/` → user registration portal
- `/admin` → admin login screen
- `/api/health` → should return `{"status": "ok", "version": "1.0.0-pilot", ...}`

Admin login uses whatever password you set for `ZCC_ADMIN_PASSWORD`.

---

## Auto-deploy on every git push

Render watches your `main` branch by default. Any `git push origin main` triggers a new build and deploy automatically. Takes 2–3 minutes.

To disable this (e.g. to only deploy from a specific branch):
- Service → Settings → Build & Deploy → toggle **Auto-Deploy** off

---

## 🆘 Common failures & fixes

| Error | What it means | Fix |
|-------|---------------|-----|
| `No module named 'flask'` during startup | `requirements.txt` wasn't found at repo root | Check that `requirements.txt` is at the top level of your repo, not in a subfolder |
| `gunicorn: command not found` | `gunicorn` missing from requirements | Already in your `requirements.txt` — pull latest code |
| Build succeeds but `502 Bad Gateway` on visit | App isn't binding to `$PORT` | Your start command must include `--bind 0.0.0.0:$PORT` exactly |
| `ModuleNotFoundError: No module named 'backend'` | Running from wrong directory | Shouldn't happen if you use the project as-is — `run.py` must be at root |
| `sqlite3.OperationalError: unable to open database file` | SQLite can't write to disk | On free tier, the filesystem IS writable but gets wiped on restart. Upgrade + add disk OR use Postgres |
| Service sleeps after 15 min | Free tier feature | Upgrade to Starter ($7/mo) OR accept the cold start (~30 sec) |
| `PYTHON_VERSION must be x.y.z format` | You entered `3.11` instead of `3.11.9` | Render requires full version: use `3.11.9` |

---

## Checking deployment logs

Service dashboard → **Logs** tab → live stream of all output.

Look for this on successful deploy:
```
==> Running 'gunicorn run:app --bind 0.0.0.0:$PORT ...'
[ZCC] Database ready at /opt/render/project/src/zcc.db
[2026-04-21 ...] [INFO] Starting gunicorn 21.2.0
[2026-04-21 ...] [INFO] Listening at: http://0.0.0.0:10000
[2026-04-21 ...] [INFO] Booting worker with pid: 18
==> Your service is live 🎉
```

---

## 💰 Cost summary

| Plan | Price | What you get | Good for |
|------|-------|--------------|----------|
| **Free** | $0 | 750 hrs/mo, sleeps after 15 min idle, no persistent disk | Demo, quick tests |
| **Starter** | $7/mo | Always-on, 0.5 GB RAM, persistent disk available | Real pilot with members |
| **Starter + Disk** | $7 + $0.25/GB-month | Everything above + SQLite survives deploys | Production pilot |

For a church event pilot with a few hundred registrations, **Starter + 1 GB disk = $7.25/mo**. That's the sweet spot.

---

## Migration from Railway

If you already set up Railway and want to switch:

1. No code changes needed — the same project works on both
2. Delete or pause the Railway service (don't want double billing)
3. Follow the Render setup above
4. Update any DNS/links pointing at the old Railway URL

Your repo can even target both — Render reads `render.yaml`, Railway reads `railway.json`, neither interferes with the other.
