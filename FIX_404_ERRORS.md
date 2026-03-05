# 🔧 FIX 404 ERRORS ON NETLIFY – TROUBLESHOOTING GUIDE

## Problem
You're getting a 404 "Page not found" error when accessing routes like:
- `/jobs`
- `/admin`
- `/recruiter`
- `/profile`
- Any other route besides `/`

## Root Cause
SPA (Single Page Application) routing isn't configured correctly. When you navigate directly to `/admin` or refresh the page, Netlify doesn't know to serve `/index.html`, so it returns 404.

---

## ✅ SOLUTION (Already Applied)

We've updated your configuration with THREE layers of SPA routing to ensure it works:

### 1. **_redirects File** (`public/_redirects`)
```
/*  /index.html  200
```
This tells Netlify to rewrite all unknown routes to index.html.

### 2. **_headers File** (`public/_headers`) – NEW
```
/*
  Cache-Control: no-cache, no-store, must-revalidate
```
Ensures proper caching and header handling.

### 3. **netlify.toml** (Enhanced)
```toml
[[redirects]]
  from = "/favicon.ico"
  to = "/favicon.ico"
  status = 200

[[redirects]]
  from = "/assets/*"
  to = "/assets/:splat"
  status = 200

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

---

## 🚀 FIX STEPS (To Apply on Netlify)

### Step 1: Clear Build Cache
Go to your **Netlify Dashboard**:
1. Click **"Deploys"**
2. Click **"Clear cache and rebuild"**
3. Wait for the build to complete (2-5 minutes)

### Step 2: Verify Files Are In dist/
Check that your build contains these files:
```
dist/
├── index.html
├── _redirects
├── _headers
├── robots.txt
├── favicon.ico
└── assets/
```

### Step 3: Test the Deployment
After rebuild completes, test these URLs:
- `https://your-site.netlify.app/` – Should work (Home)
- `https://your-site.netlify.app/jobs` – Should work (Jobs page)
- `https://your-site.netlify.app/admin` – Should work (Admin panel, might redirect to login)
- `https://your-site.netlify.app/profile` – Should work (Profile, might redirect to login)
- Refresh the page (F5) – Should NOT return 404

---

## 📝 WHAT TO VERIFY IN NETLIFY DASHBOARD

### 1. Deploy Settings
Go to **Site Settings** → **Build & Deploy** → **Build settings**:
- ✅ Build command: `npm run build`
- ✅ Publish directory: `dist`
- ✅ Node version: Should be modern (18+)

### 2. Redirects
Go to **Site Settings** → **Build & Deploy** → **Redirects/edge functions**:
- Should show redirect rules from `netlify.toml`
- Should see: `/*` → `/index.html 200`

### 3. Build Logs
Go to **Deploys** → Click latest deploy → **Deploy log**:
- Look for: `command = "npm run build"` executed successfully
- Look for: `✓ built in XXs`
- Should NOT show build errors

---

## 🔍 LOCAL TESTING (Before Pushing Again)

Test your build locally:

```bash
# Build
npm run build

# Preview production build
npm run preview
```

Visit `http://localhost:4173/` and test:
- ✅ Click navbar links (no 404)
- ✅ Navigate to `/jobs`, `/admin`, `/profile` etc.
- ✅ Refresh page (F5) – should not 404
- ✅ Open DevTools Console – no errors

If this works locally but not on Netlify, the issue is with Netlify configuration (cache, build settings, etc.). Try "Clear cache and rebuild" on Netlify.

---

## 🆘 IF STILL NOT WORKING

### Option 1: Force Rebuild
```bash
# 1. Make a small change and push
git add .
git commit -m "Fix 404 routing - force rebuild"
git push origin main

# 2. Netlify auto-redeploys
# 3. Wait 2-5 minutes
# 4. Test the routes
```

### Option 2: Clear Everything and Redeploy
1. Go to **Netlify Dashboard**
2. Click **"Site settings"** → **"Danger zone"**
3. Click **"Clear entire cache"**
4. Go to **"Deploys"** → **"Clear cache and rebuild"**
5. Wait for build to complete
6. Test routes

### Option 3: Check Deployment Logs
1. **Netlify Dashboard** → **Deploys**
2. Click the failed/latest deploy
3. Click **"Deploy log"**
4. Look for errors:
   - `npm install` failures
   - `npm run build` failures
   - File permission issues

---

## ✨ WHAT WAS CHANGED IN YOUR PROJECT

### Files Updated:
- ✅ `netlify.toml` – Added explicit redirect rules
- ✅ `public/_redirects` – Recreated with proper formatting
- ✅ `public/_headers` – NEW file for caching and headers

### Build Output Changes:
- ✅ `dist/_headers` – Now included
- ✅ `dist/_redirects` – Now included  
- ✅ All other files – unchanged

---

## 📚 NETLIFY DOCS

For more info, see:
- **SPA Routing:** https://docs.netlify.com/routing/overview/
- **Redirects:** https://docs.netlify.com/routing/redirects/
- **Headers:** https://docs.netlify.com/routing/headers/
- **Debugging:** https://docs.netlify.com/site-builds/builds/#debugging-your-build

---

## ✅ VERIFICATION CHECKLIST

After applying fixes:

- [ ] `npm run build` completes without errors
- [ ] `dist/_redirects` file exists
- [ ] `dist/_headers` file exists
- [ ] `netlify.toml` exists in project root
- [ ] Netlify build logs show ✓ built successfully
- [ ] Test `/jobs` → loads (no 404)
- [ ] Test `/admin` → loads or redirects to login (no 404)
- [ ] Refresh page → no 404
- [ ] `npm run preview` locally shows same behavior

---

## 🎯 NEXT STEPS

1. **Ensure latest code is pushed:**
   ```bash
   git add .
   git commit -m "Add _headers file and enhance netlify.toml"
   git push origin main
   ```

2. **Trigger rebuild on Netlify:**
   - Deploys → Clear cache and rebuild
   - Or wait for auto-deploy from git push

3. **Test your live URL:**
   - Visit `/admin`, `/jobs`, `/profile`
   - Refresh page (F5)
   - Should work without 404

4. **If still failing:**
   - Follow "IF STILL NOT WORKING" section above

---

## 💡 WHY THIS HAPPENS

Your site is a **Single Page Application (SPA)**:
- All routing happens in the browser (React Router)
- When you navigate with links, React handles it
- But when you **direct navigate** or **refresh**, the browser requests `/admin` from the server
- Without SPA routing, Netlify can't find `/admin` folder on disk
- So it returns 404

The solution is to tell Netlify: "If file doesn't exist, serve `/index.html`"
Then React Router takes over and displays the correct page.

---

## 🆗 YOU'RE NOT ALONE

This is a **very common issue** with SPA deployments. The fixes above work for:
- React Router apps
- Vue Router apps
- Angular apps
- Any client-side router

---

**Questions?** See Netlify's official SPA routing guide:
https://docs.netlify.com/routing/overview/#redirects

**Status:** After clearing cache and rebuilding, the 404 should be resolved! 🎉
