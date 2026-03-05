Dasvand Technologies
Job & Internship Portal – Version 1

1. Project Overview
The Job & Internship Portal – Version 1 is a scalable recruitment platform developed by Dasvand Technologies.
The platform connects job seekers, recruiters, and administrators through a structured, secure, and enterprise-ready web application.
This version focuses on delivering a production-ready foundation with essential hiring, management, communication, and payment features.

2. Current Scope (Frontend Version)
This repository currently contains:
Responsive SaaS-style UI
Corporate-level design
Multi-page structure
Dashboard UI mockups
Reusable components
SEO-friendly structure

⚠️ Note:
This is a frontend-only implementation. No backend logic or database is included in this version.

🏗️ Platform Modules
1️. Job Seeker Module

Registration & Login UI
Profile Creation (Education, Skills, Resume Upload)
Job Search with Filters
Application Dashboard
Notification Panel

2️. Recruiter Module
Recruiter Registration
Company Profile Management
Job Posting Lifecycle (Create / Edit / Close)
Applicant Management
Resume Download UI

3️. Admin Panel
Centralized Dashboard
User Management
Job Approval Interfac
Basic Reports UI
Role-Based Access Control (RBAC)
Audit Log Layout

4️. Communication & Campaign Module
Email Notification System UI
Job Alerts Interface
Broadcast Messaging Panel
Email Template Manager
Campaign Logs Dashboard

5️. Payment & Security
Payment Integration UI (Indian Gateway Ready)
Transaction Log Interface
Webhook Status Layout
Security Feature Display
Security Features Planned:
Password Hashing
CSRF Protection
SQL Injection Protection
Automated Backups

* Design System
Primary Color: Deep Blue / Indigo
Accent Color: Teal / Subtle Purple
Background: White + Light Grey
Font: Inter / Poppins / DM Sans
Border Radius: 8–12px
Soft Shadows
Clean Grid Layout
Fully Responsive (Desktop / Tablet / Mobile)

* Tech Stack (Frontend)
HTML5
TailwindCSS / Modern CSS
Responsive Grid System
Reusable UI Components

Semantic SEO Tags

Optimized Performance

---

## 🚀 Deploy the App (Netlify – Complete Guide)

This is a **frontend-only** React + Vite + TypeScript + TailwindCSS application, fully optimized for Netlify deployment.

### ✅ Pre-Deployment Checklist

Before deploying, ensure:

- ✔ `npm run build` completes successfully locally
- ✔ `netlify.toml` exists in project root
- ✔ `public/_redirects` file exists
- ✔ All environment variables are set (no hardcoded API keys)
- ✔ Project is pushed to GitHub/GitLab/Bitbucket
- ✔ All files including `src/` folder are committed and pushed

### 📋 Option 1 – Drag & Drop Deploy (Fastest)

For quick testing or manual deploys:

1. **Build locally:**
   ```bash
   npm run build
   ```
   This creates a `dist` folder with all production assets.

2. **Deploy to Netlify:**
   - Go to [netlify.com](https://netlify.com)
   - Click **"Deploy"** in the top navigation
   - Select **"Deploy manually"**
   - Drag the entire `dist` folder onto the Netlify drop zone
   - Your site is live immediately!

### 🔄 Option 2 – Git-Based Deploy (Recommended – Automated)

For continuous integration and automatic deployments on every push:

#### Step 1: Push to GitHub

```bash
git add .
git commit -m "Ready for Netlify deployment"
git push origin main
```

#### Step 2: Connect to Netlify

1. Visit [netlify.com](https://netlify.com) and sign in
2. Click **"New site from Git"**
3. Select your Git provider (GitHub, GitLab, or Bitbucket)
4. Authorize and select your repository
5. Select the branch to deploy (e.g., `main`)

#### Step 3: Configure Build Settings

Netlify will auto-detect these from `netlify.toml`, but you can manually set:

| Setting | Value |
|---------|-------|
| **Build command** | `npm run build` |
| **Publish directory** | `dist` |
| **Node version** | `18` |

#### Step 4: Set Environment Variables

1. Go to **Site Settings** → **Build & Deploy** → **Environment**
2. Add any required secrets:
   - `VITE_OPENAI_KEY` – (optional) OpenAI API key for chatbot
   - `VITE_CHATBOT_API_URL` – (optional) Custom chatbot backend URL

> **⚠️ SECURITY:** Never commit API keys to source control. Always set secrets via Netlify's dashboard.

#### Step 5: Deploy

Click **"Deploy site"** and Netlify will:
- Clone your repository
- Run `npm run build`
- Upload `dist` folder
- Assign your site a unique URL

your-site.netlify.app is now live!

### 🔧 Configuration Files Explained

#### netlify.toml

Located in the project root, this file configures Netlify:

```toml
[build]
  command = "npm run build"
  publish = "dist"
  environment = { NODE_VERSION = "18" }

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

**What it does:**
- Tells Netlify how to build the project (`npm run build`)
- Specifies where to publish from (`dist` folder)
- **Critically**, the `[[redirects]]` rule ensures all client-side routes work:
  - `/jobs` → `/index.html` (React Router handles it)
  - `/admin` → `/index.html`
  - `/profile` → `/index.html`
  - RefreshingPages won't return 404

#### public/_redirects

This file provides an additional layer of SPA routing support:

```plaintext
/*  /index.html  200
```

**Why both?** Netlify.toml is the standard; `_redirects` provides compatibility or redundancy.

### 🧪 Verify Your Build (Important!)

Before deploying, always test locally:

```bash
npm run build
npm run preview
```

Visit `http://localhost:4173` and test:
- ✔ Home page loads
- ✔ All routes work (click nav links)
- ✔ Refresh on any page (should not 404)
- ✔ Chatbot opens (if API key is set)
- ✔ Sign in/logout flows work

### 🐛 Troubleshooting Deployment Errors

#### Error: "Cannot find module src/main.tsx"

**Cause:** Either the file is missing, or `src/` folder not pushed to GitHub.

**Fix:**
```bash
# Verify src/main.tsx exists locally
ls -la src/main.tsx

# Commit all files
git add src/
git commit -m "Add source files"
git push
```

#### Error: "Build failed – vite not found"

**Cause:** Dependencies not installed on Netlify.

**Fix:**
- Netlify should auto-run `npm install`, but check:
- Go to **Site Settings** → **Build & Deploy** → **Build settings**
- Ensure **Build command** is exactly: `npm run build`

#### Routes return 404 after deploy

**Cause:** Redirect rules not applied.

**Fix:**
1. Verify `netlify.toml` `[[redirects]]` section exists
2. Verify `public/_redirects` file exists
3. Check Netlify deploy logs for errors
4. Redeploy: **Deploys** → **Clear cache and rebuild**

#### Chatbot not working

**Cause:** Missing API key or wrong environment variable name.

**Fix:**
1. In Netlify dashboard: **Site Settings** → **Environment**
2. Add: `VITE_OPENAI_KEY` = `sk-...` (OpenAI key)
3. To avoid exposing keys, prefer: `VITE_CHATBOT_API_URL` pointing to your own proxy
4. Redeploy

### 📊 Deploy Status & Monitoring

After deployment:

1. **View build logs:**
   - Netlify Dashboard → **Deploys** → click any deploy → **Deploy log**

2. **Test routes:**
   - Home: `https://your-site.netlify.app/`
   - Jobs: `https://your-site.netlify.app/jobs`
   - Admin: `https://your-site.netlify.app/admin`
   - (All should load without 404)

3. **Monitor performance:**
   - Netlify **Analytics** tab
   - Real-time request logs
   - Bandwidth usage

### 🔐 Production Best Practices

- ✅ Use Netlify environment variables for all secrets
- ✅ Never commit `.env` file (it's in `.gitignore`)
- ✅ Use a **server-side proxy** for OpenAI calls (don't expose key in frontend)
- ✅ Enable **HTTPS** (automatic on Netlify)
- ✅ Monitor build logs after each deploy
- ✅ Use a **custom domain** after testing (Domain settings)

---

## 🛠 Environment Variables


## 🛠 Environment Variables

### Development Setup

Create a `.env` file in the project root (already in `.gitignore`):

```bash
# .env (development)
VITE_OPENAI_KEY=sk-proj-xxxxxxxxxxxxx
VITE_CHATBOT_API_URL=http://localhost:3000
```

> **Note:** Do **NOT** commit `.env` to Git.

### Vite Environment Variables

Since this project uses **Vite**, all environment variables must:
- Be prefixed with `VITE_` (Vite convention)
- Be defined in `.env`, `.env.local`, or Netlify dashboard
- Be accessed via `import.meta.env.VITE_*` in code

### Currently Supported Variables

| Variable | Purpose | Example |
|----------|---------|---------|
| `VITE_OPENAI_KEY` | OpenAI API key (optional) | `sk-proj-...` |
| `VITE_CHATBOT_API_URL` | Custom chatbot backend URL (optional) | `https://api.example.com` |

### Usage in Code

```typescript
// Access environment variables
const apiKey = import.meta.env.VITE_OPENAI_KEY;
const chatbotUrl = import.meta.env.VITE_CHATBOT_API_URL;

// Fallback if not set
const key = import.meta.env.VITE_OPENAI_KEY || 'fallback-value';
```

### Setting Variables on Netlify

1. Go to **Site Settings** → **Build & Deploy** → **Environment**
2. Click **"Edit variables"**
3. Add your secrets:
   - **Key:** `VITE_OPENAI_KEY`
   - **Value:** `sk-proj-xxxxx...`
4. Click **Save**
5. Redeploy site

### Security Best Practices

⚠️ **CRITICAL:**

- Never commit `.env` to source control
- Never expose API keys in frontend builds
- For production, use a **server-side proxy** for API calls:

  ```typescript
  // Instead of calling OpenAI directly...
  // Call your own backend proxy:
  const response = await fetch('https://yourserver.com/api/chat', {
    method: 'POST',
    body: JSON.stringify({ message })
  });
  ```

- API keys in frоntend builds are visible in network tabs and source code
- Prefer Netlify environment variables + server proxy for sensitive operations

---

## 📁 Project Structure
This is a static, frontend-only React/Vite application. There are two easy
ways to get it online:

```
talent-gateway-main/
├── public/
│   ├── _redirects          # SPA routing rules (Netlify)
│   ├── favicon.ico
│   ├── robots.txt
│   └── placeholder.svg
├── src/
│   ├── assets/             # Images, logos
│   ├── components/         # React components (UI, layouts)
│   │   ├── ui/             # shadcn/ui components
│   │   ├── home/           # Homepage sections
│   │   ├── Layout.tsx
│   │   ├── Navbar.tsx
│   │   ├── Footer.tsx
│   │   ├── Chatbot.tsx
│   │   └── ProtectedRoute.tsx  # Auth guard
│   ├── context/
│   │   └── AuthContext.tsx # Simulated auth (localhost)
│   ├── hooks/              # Custom React hooks
│   ├── lib/                # Utility functions
│   ├── pages/              # Page components (routed)
│   │   ├── Index.tsx
│   │   ├── Jobs.tsx
│   │   ├── JobSeeker.tsx
│   │   ├── Recruiter.tsx
│   │   ├── AdminPanel.tsx
│   │   ├── Profile.tsx
│   │   ├── Settings.tsx
│   │   ├── SignIn.tsx
│   │   ├── GetStarted.tsx
│   │   ├── About.tsx
│   │   ├── Contact.tsx
│   │   ├── Privacy.tsx
│   │   └── NotFound.tsx
│   ├── test/               # Unit tests
│   ├── App.tsx             # Main app & routes
│   ├── App.css
│   ├── index.css           # Tailwind + design tokens
│   ├── main.tsx            # React entry point
│   └── vite-env.d.ts       # Vite types
├── index.html              # HTML entry point
├── package.json
├── package-lock.json
├── tsconfig.json           # TypeScript config
├── vite.config.ts          # Vite build config
├── vitest.config.ts        # Test config
├── tailwind.config.ts      # Tailwind config
├── postcss.config.js       # PostCSS config
├── eslint.config.js        # ESLint config
├── netlify.toml            # 🔑 Netlify deployment config
├── components.json         # shadcn/ui config
└── bun.lockb               # Lock file (Bun package manager)
```

This is a static, frontend-only React/Vite application. Key files for deployment:

