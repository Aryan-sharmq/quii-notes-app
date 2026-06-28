# Deploy Quill to Render (demo mode)

This gets you a public, shareable URL. It runs in DEMO mode (placeholder stamps).
Read the two caveats at the bottom before you add a real key.

## Steps (manual — the reliable path)

1. Put these files in a new GitHub repo (quill.js + package.json). Push it.

   ```cmd
   cd <folder-with-quill.js>
   git init
   git add quill.js package.json render.yaml DEPLOY.md
   git commit -m "Quill"
   git branch -M main
   git remote add origin https://github.com/Aryan-sharmq/quill.git
   git push -u origin main
   ```

2. On render.com → New + → Web Service → connect that repo.
3. Settings:
   - Runtime: Node
   - Build command:  npm install
   - Start command:  node quill.js
   - Instance type:  Free
4. Create. First build takes a couple of minutes. You get a URL like
   https://quill-xxxx.onrender.com — that's your shareable link.

The app already listens on Render's PORT, so nothing else to configure.

## Two things to know (free tier)

- COLD START: after 15 min of no traffic the service sleeps; the next visitor
  waits ~1 minute for it to wake. Normal for free tier.
- NO PERSISTENCE + SCHEDULER SLEEPS: the data file resets on every sleep/redeploy,
  and the autopilot scheduler only runs while the service is awake. Every visitor
  gets a fresh seeded desk. Fine for a demo; not a durable multi-user app.

## DO NOT do this yet

Do NOT set ANTHROPIC_API_KEY on the public deploy while it's a single shared desk
with autopilot. Anyone hitting the URL (and the scheduler) would spend YOUR credits.
Keep the public version in demo mode until you've added per-user auth.

When you're ready for the durable version: swap the store functions to Supabase,
add auth, and either upgrade to a paid instance or keep it warm.
