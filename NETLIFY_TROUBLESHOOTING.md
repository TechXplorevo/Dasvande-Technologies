# 📋 NETLIFY DEPLOYMENT TROUBLESHOOTING GUIDE

Complete solutions for common Netlify deployment issues.

---

## 🔴 ISSUE #1: 404 "Page Not Found" Errors

### Symptoms
- Routes like `/jobs`, `/admin`, `/profile` return 404
- Home page `/` works fine
- Works locally with `npm run preview` but not on Netlify

### Cause
SPA routing not configured. Netlify doesn't know to serve `index.html` for unknown routes.

### Solution
```bash
# 1. Push to GitHub
git add .
git commit -m "Fix SPA routing"
git push origin main

# 2. On Netlify Dashboard:
# Deploys → Clear cache and rebuild
```

### Verify Fix
- ✅ Visit `/jobs` – loads without 404
- ✅ Visit `/admin` – loads without 404  
- ✅ Refresh page (F5) – no 404

### Files Involved
- ✅ `public/_redirects` – SPA routing rules
- ✅ `netlify.toml` – Explicit redirect config
- ✅ `public/_headers` – Caching/headers

---

## 🔴 ISSUE #2: Build Fails with "npm not found"

### Symptoms
- Netlify build log shows: `npm: command not found`
- Build fails immediately

### Cause
Node.js or npm not installed on Netlify build environment.

### Solutions
```toml
# In netlify.toml, ensure Node version is specified:
[build]
  command = "npm run build"
  publish = "dist"
  environment = { NODE_VERSION = "18" }
```

Or on Netlify Dashboard:
1. **Site Settings** → **Build & Deploy** → **Build environment**
2. Add: `NODE_VERSION = 18`
3. Redeploy

### Verify Fix
- ✅ Build logs show `npm install` and `npm run build` executing
- ✅ Build completes with ✓ built in XXs

---

## 🔴 ISSUE #3: Module Not Found / Cannot Resolve

### Symptoms
- Build fails with: "Cannot resolve src/main.tsx"
- Or: "Cannot resolve @/components/..."

### Cause
Source files not pushed to Git, or incorrect import paths.

### Solutions

**Check 1: Source files committed**
```bash
# Verify src/ folder is in Git
git ls-files src/ | head -5

# If empty, add and commit
git add src/
git commit -m "Add source files"
git push origin main
```

**Check 2: Correct import paths**
- Use `@/` for imports (configured in `vite.config.ts`)
- Example: `import { Button } from "@/components/ui/button"`

**Check 3: tsconfig.json exists**
```bash
# Verify file exists
ls -la tsconfig.json
```

### Verify Fix
- ✅ Build log shows no "Cannot resolve" errors
- ✅ All modules transform successfully

---

## 🔴 ISSUE #4: Asset Paths Broken (CSS/JS/Images)

### Symptoms
- Site loads but look broken (no styling, no images)
- DevTools Network tab shows 404 for `/assets/*`
- CSS and JS files aren't loading

### Cause
Vite base path not set correctly, or assets not published.

### Solutions

**Check 1: Vite base path**
```typescript
// vite.config.ts
export default defineConfig({
  base: "/",  // This must be "/" for root deployment
  // ... rest of config
});
```

**Check 2: Publish directory**
- Netlify Dashboard → **Site Settings** → **Build & Deploy**
- Publish directory must be: `dist`

**Check 3: Assets in dist**
```bash
# Verify assets folder exists
ls -la dist/assets/

# Should show CSS and JS files
```

### Verify Fix
- ✅ CSS loads (DevTools Network shows 200 for .css)
- ✅ JavaScript loads (DevTools Network shows 200 for .js)
- ✅ Images display correctly
- ✅ Site looks styled and complete

---

## 🔴 ISSUE #5: Environment Variables Not Working

### Symptoms
- Chatbot is broken (no API responses)
- `import.meta.env.VITE_*` returns undefined
- Works locally but not on Netlify

### Cause
Environment variables not set on Netlify, or using wrong variable names.

### Solutions

**Step 1: Set on Netlify**
1. **Site Settings** → **Build & Deploy** → **Environment**
2. Click **"Edit variables"**
3. Add:
   - Key: `VITE_OPENAI_KEY`
   - Value: `sk-proj-xxxxx...`
4. Click **Save**

**Step 2: Redeploy**
- Go to **Deploys**
- Click **"Trigger deploy"** → **"Deploy site"**

**Step 3: Verify in Code**
```typescript
// Code must use correct variable name
const apiKey = import.meta.env.VITE_OPENAI_KEY;

// Will be undefined if:
// - Variable not set on Netlify
// - Name doesn't start with VITE_
// - Build happened before setting variable
```

### Verify Fix
- ✅ Chatbot responds (test in browser console)
- ✅ DevTools shows API requests succeeding
- ✅ No "undefined" values in network requests

---

## 🔴 ISSUE #6: Site Stuck on Old Version

### Symptoms
- Push new changes but site doesn't update
- Old content still showing on Netlify
- Local `npm run preview` shows new content

### Cause
Netlify caching or failed to rebuild.

### Solutions

**Step 1: Clear Cache**
1. Go to **Deploys**
2. Click **"Clear cache and rebuild"**
3. Wait 2-5 minutes

**Step 2: Force Rebuild**
```bash
# Make a small change and push
echo "# force rebuild" >> README.md
git add README.md
git commit -m "Force rebuild"
git push origin main
```

**Step 3: Check Build Log**
- Click latest deploy
- Click **"Deploy log"**
- Verify it shows successful build

### Verify Fix
- ✅ New content visible on live site
- ✅ Build date is recent

---

## 🔴 ISSUE #7: CORS or API Errors

### Symptoms
- API requests fail with CORS error
- Console shows: "Access to XMLHttpRequest blocked by CORS"

### Cause
API doesn't allow requests from Netlify domain.

### Solutions

**Option 1: Use Server Proxy**
- Create a backend API that makes requests
- Call your backend from frontend (avoids CORS)
- Set `VITE_CHATBOT_API_URL=https://your-api.com`

**Option 2: Server Sets CORS Headers**
- Your API must include: `Access-Control-Allow-Origin: *`
- Contact API provider to enable CORS

**Option 3: Use a CORS Proxy** (Not recommended for production)
```typescript
// Temporary workaround
const proxyUrl = "https://cors-anywhere.herokuapp.com/";
const response = await fetch(proxyUrl + apiUrl);
```

### Verify Fix
- ✅ No CORS errors in DevTools Console
- ✅ API requests show 200 status
- ✅ Chatbot responses appear

---

## 🔴 ISSUE #8: Deploy Works but ChatBot Broken

### Symptoms
- Chatbot opens but doesn't respond
- Console shows error or no API call
- Works locally with API key

### Cause
Missing or incorrect API key on Netlify.

### Solutions

**Step 1: Verify Environment Variable**
1. Netlify Dashboard → **Site Settings** → **Environment**
2. Ensure `VITE_OPENAI_KEY` is set with actual key
3. If missing, add it

**Step 2: Redeploy**
- **Deploys** → **Trigger deploy** → **Deploy site**

**Step 3: Test Locally First**
```bash
# Add to .env locally
VITE_OPENAI_KEY=sk-proj-xxxxx...

# Test
npm run build
npm run preview

# Test chatbot at http://localhost:4173
```

**Step 4: Verify API Key is Valid**
- Go to https://platform.openai.com/account/api-keys
- Ensure key is not expired or revoked
- Copy key exactly (no extra spaces)

### Verify Fix
- ✅ Chatbot sends/receives messages
- ✅ DevTools Network shows successful API call
- ✅ No errors in Console tab

---

## 🔴 ISSUE #9: File Size/Performance Issues

### Symptoms
- Build warning: "Some chunks are larger than 500 kB"
- Site loads slowly
- JavaScript bundle very large

### Cause
Large JavaScript bundle not code-split.

### Solutions

**Option 1: Code Splitting** (Recommended)
```typescript
// In your route config, use lazy loading:
import { lazy, Suspense } from 'react';

const AdminPanel = lazy(() => import('./pages/AdminPanel'));

// Use with Suspense wrapper
<Suspense fallback={<div>Loading...</div>}>
  <AdminPanel />
</Suspense>
```

**Option 2: Dynamic Imports**
```typescript
// Lazy load heavy components
const ChatBot = lazy(() => import('./components/Chatbot'));
```

**Option 3: Upgrade Build Config** (Advanced)
```typescript
// vite.config.ts
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          'react-vendors': ['react', 'react-dom', 'react-router-dom'],
        }
      }
    },
    // Increase chunk size warning limit
    chunkSizeWarningLimit: 1000,
  }
});
```

### Verify Fix
- ✅ Build shows chunks < 500 kB
- ✅ Site loads faster
- ✅ No visual degradation

---

## 🟢 COMMON SUCCESS INDICATORS

Your Netlify deployment is working correctly if:

✅ Build log shows:
```
publish: "dist"
✓ built in XXs
```

✅ Site loads at https://your-site.netlify.app

✅ All routes accessible:
- `/` loads
- `/jobs` loads (no 404)
- `/admin` loads (no 404)
- Refresh page (F5) doesn't 404

✅ Features work:
- Sign in/logout works
- Dashboards load
- Chatbot responds
- Images display
- CSS applied

✅ DevTools Network:
- All `.js` files: 200 OK
- All `.css` files: 200 OK
- API calls: 200 OK (if using external API)

---

## 📞 GETTING MORE HELP

### Check These First:
1. **Netlify Build Logs** → Deploys → Click deploy → Deploy log
2. **Site Settings** → Build & Deploy → Check all settings
3. **Environment** → Verify API keys are set
4. **DevTools** → Network & Console tabs → Look for errors

### Official Docs:
- Netlify Docs: https://docs.netlify.com
- Vite Docs: https://vitejs.dev
- React Router Docs: https://reactrouter.com

### Still Stuck?
1. Take a screenshot of the error
2. Check Netlify build logs (full text)
3. Review `DEPLOYMENT.md` and `FIX_404_ERRORS.md`
4. Try the "Force Rebuild" solution above

---

## ✅ CHECKLIST BEFORE SUPPORT

If you need help, prepare:
- [ ] Build log (Netlify Deploys → Deploy log)
- [ ] Error message (console, DevTools, build log)
- [ ] What works and what doesn't
- [ ] URL of deployed site
- [ ] Screenshot of issue

This helps diagnose faster! 🚀

---

**Last Updated:** March 3, 2026
**For:** Dasvande Technologies Job & Internship Portal
**Framework:** React + Vite
**Deployment:** Netlify
