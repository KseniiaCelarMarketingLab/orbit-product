# ORBIT — Marketing Playbook for SMBs (Interactive Product)

The gamified, interactive web version of the ORBIT Marketing Playbook.

## Deploy to Vercel via GitHub

### Step 1 — Push to GitHub
1. Create a new repository on [github.com](https://github.com/new)
2. Name it `orbit-product` (or anything you like)
3. Run in your terminal:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/orbit-product.git
git push -u origin main
```

### Step 2 — Deploy on Vercel
1. Go to [vercel.com](https://vercel.com) → **Add New Project**
2. Import your GitHub repository
3. Leave all settings as default
4. Click **Deploy**

Live in ~30 seconds at `https://orbit-product.vercel.app`

### Step 3 — Custom Domain (optional)
Vercel → Project Settings → Domains → add your domain. Free SSL included.

---

## Files
- `index.html` — Full interactive gamified playbook
- `vercel.json` — Vercel static deployment config
- `README.md` — This file

## Payment
Stripe link (`https://buy.stripe.com/9B67sK5aaer31NJ7tv0Jq03`) is embedded in the CTA buttons.
To update, search for `buy.stripe.com` in `index.html`.
