# Portfolio & Risk Management Dashboard (Public 5-Asset Demo)

Self-contained static HTML showcase powered by **100% synthetic demo data** across 5 clean assets (**HYPE, BTC, US TREASURY, GLD, QQQ**) with zero private balances, wallet addresses, or live portfolio holdings.

## Publish on GitHub Pages (2 minutes)

1. Create a new **public** GitHub repository (for example `portfolio-risk-demo`).
2. Upload `index.html` and `.nojekyll` (or push this folder with git):
   ```bash
   git init
   git add index.html .nojekyll README.md
   git commit -m "Add 5-asset synthetic demo dashboard"
   git branch -M main
   git remote add origin https://github.com/<your-username>/portfolio-risk-demo.git
   git push -u origin main
   ```
3. In GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `/ (root)` → Save**.
4. Your live demo URL will appear at `https://<your-username>.github.io/portfolio-risk-demo/`.
