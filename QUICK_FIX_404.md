# 🚨 QUICK FIX – 404 ERRORS ON NETLIFY

## You're seeing: "Page not found" on `/jobs`, `/admin`, etc.

### ✅ INSTANT FIX (2 steps, 5 minutes)

**Step 1: Push Latest Code**
```bash
# In your terminal:
git add .
git commit -m "Fix SPA routing for Netlify"
git push origin main
```

**Step 2: Clear Cache on Netlify**
1. Go to your Netlify site: https://app.netlify.com
2. Click **"Deploys"** tab
3. Click **"Clear cache and rebuild"** button
4. Wait 2-5 minutes for build
5. Done! ✅

---

## What This Does
- Pushes the updated routing configuration
- Tells Netlify to rebuild with latest settings
- Fixes the SPA routing so all routes work

---

## Test It Works
After rebuild completes, visit:
- `https://your-site.netlify.app/jobs` ← Should load (no 404)
- `https://your-site.netlify.app/admin` ← Should load (no 404)
- Refresh page (F5) ← Should NOT show 404

---

## Still Not Working?
See: `FIX_404_ERRORS.md` for detailed troubleshooting

---

✅ Most sites fixed by the above 2 steps!
