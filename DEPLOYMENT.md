# 🚀 Deployment Guide – Dasvande Technologies

Complete step-by-step guide for deploying to Netlify.

## ✅ Pre-Deployment Verification

Run this checklist **before** deploying:

### 1. Verify Build Succeeds Locally

```bash
npm run build
```

Expected output:
```
✓ 2947 modules transformed.
dist/index.html
dist/assets/...
✓ built in 13s
```

**Troubleshoot if fails:**
- Ensure Node.js 18+ is installed: `node --version`
- Clear cache: `rm -rf node_modules dist && npm install`
- Check for TypeScript errors: `npm run lint`

### 2. Verify Production Preview

```bash
npm run build
npm run preview
```

Visit `http://localhost:4173` and test:
- ✔ Home page loads
- ✔ Click all navbar links (no 404)
- ✔ Sign In page works
- ✔ Deep link to `/admin` works
- ✔ Refresh page in DevTools (should not 404)
- ✔ Chatbot opens (bottom right)

### 3. Verify dist Folder Contents

```bash
ls -la dist/
```

Must contain:
- ✔ `index.html` (main entry point)
- ✔ `assets/` folder (CSS, JS, images)
- ✔ `_redirects` file (SPA routing)
- ✔ `favicon.ico`

### 4. Verify Configuration Files

```bash
# Check netlify.toml
cat netlify.toml

# Check _redirects
cat public/_redirects

# Check vite.config.ts
cat vite.config.ts | grep -A2 "base:"
```

Expected:
- `netlify.toml`: `command = "npm run build"` and `publish = "dist"`
- `_redirects`: `/*  /index.html  200`
- `vite.config.ts`: `base: "/"`

### 5. Verify Git Status

```bash
git status
```

Ensure:
- ✔ All important files are tracked
- ✔ `.env` is NOT included (in .gitignore)
- ✔ `node_modules/` is NOT included
- ✔ `dist/` is NOT committed (build output)

```bash
# Commit everything
git add .
git commit -m "Ready for deployment"
git push origin main
```

---

## 🔄 Deployment Steps

### Option 1: Automatic (Git-Based) – Recommended

1. **Ensure repository is on GitHub/GitLab/Bitbucket**
   ```bash
   git remote -v  # Should show your repo URL
   git push origin main
   ```

2. **Connect to Netlify**
   - Go to [netlify.com](https://netlify.com)
   - Click **"New site from Git"**
   - Choose your Git provider
   - Authorize and select your repository

3. **Netlify Auto-Detects Configuration**
   - Reads `netlify.toml` automatically
   - Sets build command: `npm run build`
   - Sets publish directory: `dist`
   - Sets Node.js version: `18`

4. **Deploy**
   - Click "Deploy site"
   - Watch the build logs (should complete in ~15-30 seconds)
   - Your site is live at `https://your-site.netlify.app`

5. **Automatic Future Deployments**
   - Every push to `main` automatically redeploys
   - No manual steps needed

### Option 2: Manual (Drag & Drop) – Quick Testing

1. **Build locally**
   ```bash
   npm run build
   ```

2. **Go to Netlify Dashboard**
   - Click **"Deploy"**
   - Select **"Deploy manually"**
   - Drag the `dist` folder onto the Netlify drop zone

3. **Done!**
   - Site is deployed
   - You get a unique URL: `https://unique-name.netlify.app`

---

## 🔧 Post-Deployment Configuration

### Set Environment Variables (if using API keys)

1. **Netlify Dashboard**
   - Go to **Site Settings**
   - Click **"Build & Deploy"**
   - Click **"Environment"**
   - Click **"Edit variables"**

2. **Add Your Secrets**
   | Key | Value |
   |-----|-------|
   | `VITE_OPENAI_KEY` | `sk-proj-xxxxx...` |
   | `VITE_CHATBOT_API_URL` | `https://api.yourdomain.com` |

3. **Redeploy**
   - Go to **Deploys**
   - Click **"Trigger deploy"** → **"Deploy site"**
   - Netlify rebuilds with new environment variables

### Custom Domain (Optional)

1. **Netlify Dashboard**
   - Go to **Domain settings**
   - Click **"Add custom domain"**
   - Enter your domain: `yourcompany.com`
   - Follow DNS configuration steps

2. **HTTPS is Automatic**
   - Netlify provides free SSL/TLS certificate
   - Redirects HTTP → HTTPS automatically

---

## 🧪 Post-Deployment Testing

### Test All Routes (No 404s)

Visit each of these and verify they load (then refresh DevTools F5):

| Route | Expected | Test |
|-------|----------|------|
| `/` | Homepage | ✔ |
| `/jobs` | Jobs listing | ✔ |
| `/about` | About page | ✔ |
| `/contact` | Contact form | ✔ |
| `/privacy` | Privacy policy | ✔ |
| `/sign-in` | Login page | ✔ |
| `/get-started` | Signup page | ✔ |

### Test Authentication Flows

1. **Sign In**
   - Click **"Sign In"** button
   - Use test credentials (see `/src/context/AuthContext.tsx`)
   - Should redirect to dashboard
   - Navbar should show **"Dashboard"** + username dropdown

2. **Sign Out**
   - Click username dropdown
   - Click **"Logout"**
   - Should show toast: "Successfully Logged Out"
   - Should redirect to home

3. **Protected Routes**
   - Open DevTools → Storage → Cookies
   - Delete `auth_user` cookie
   - Try visiting `/admin` → should redirect to `/sign-in`

### Test Chatbot

1. **Open Chatbot**
   - Look for chat icon (bottom right)
   - Click to open
   - Type a message
   - Should get a response (real or fallback)

2. **Monitor Network Tab**
   - DevTools → Network
   - Send a chat message
   - Check if it calls OpenAI API or your custom backend
   - Verify no errors in Console tab

### Test Responsiveness

1. **DevTools → Device Toggle**
   - Test on Mobile (iPhone 12)
   - Test on Tablet (iPad)
   - Test on Desktop
   - All routes and buttons should work

2. **Zoom In/Out**
   - Test at 125%, 150%, 200%
   - Layout should remain usable

---

## 🔍 Debugging Build Failures

### Build Log Not Found

Netlify Dashboard → **Deploys** → Click failed deploy → **Deploy log**

### Common Errors & Fixes

#### ❌ "Cannot resolve src/main.tsx"
- **Cause:** Source files not pushed to GitHub
- **Fix:** `git add src/ && git push`

#### ❌ "vite: command not found"
- **Cause:** Dependencies not installed
- **Fix:** Netlify should auto-run `npm install`. If not:
  - Redeploy with **"Clear cache and rebuild"**
  - Check Site Settings → Build & Deploy → Build command

#### ❌ "Routes return 404 after deploy"
- **Cause:** Redirects not configured
- **Fix:** Ensure `netlify.toml` and `public/_redirects` exist
  - Redeploy

#### ❌ "Chatbot API key missing"
- **Cause:** Environment variable not set
- **Fix:** Add to Netlify **Site Settings** → **Environment**
  - Redeploy

---

## 📊 Monitoring & Updates

### View Deployment Status

**Netlify Dashboard:**
- **Analytics** - Real-time traffic
- **Deploys** - Deployment history
- **Logs** - Build and runtime logs

### Keep Dependencies Updated

Periodically update dependencies:

```bash
npm update
npm run build  # Test before pushing
git add package*.json
git commit -m "Update dependencies"
git push origin main
```

Netlify will auto-redeploy!

---

## 🔒 Security Checklist

- ✔ No API keys in source code (use .env)
- ✔ .env file is in .gitignore
- ✔ Secrets stored in Netlify environment settings
- ✔ Use server-side proxy for sensitive operations
- ✔ HTTPS is enabled (automatic on Netlify)
- ✔ Regular security audits: `npm audit`

---

## 📞 Support & Resources

- **Netlify Docs:** https://docs.netlify.com
- **Vite Docs:** https://vitejs.dev
- **React Docs:** https://react.dev
- **Troubleshooting:** Check Netlify or Vite official docs

---

## ✨ You're Deployed!

Your Dasvande Technologies portal is now live on Netlify. Monitor the deployment logs and test all features.

**Next Steps:**
- Share your live URL with the team
- Collect feedback
- Plan backend integration
- Monitor analytics and performance

🎉 **Congratulations!**
