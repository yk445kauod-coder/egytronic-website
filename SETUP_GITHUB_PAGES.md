# 🚀 Setup GitHub Pages & CI/CD

This guide will help you enable GitHub Pages and set up automatic deployment.

## Option 1: Enable GitHub Pages (Recommended)

### Step 1: Repository Settings
1. Go to your repository: https://github.com/yk445kauod-coder/egytronic-website
2. Click **Settings** (top right)
3. Scroll down to **Pages** section

### Step 2: Configure Pages
1. Under "Build and deployment"
2. Select **Source**: `Deploy from a branch`
3. Select **Branch**: `master` (or `main`)
4. Select **Folder**: `/ (root)`
5. Click **Save**

### Step 3: Enable Workflow Permissions
1. Go to **Settings** → **Actions** → **General**
2. Under "Workflow permissions"
3. Select: **Read and write permissions**
4. Check: **Allow GitHub Actions to create and approve pull requests**
5. Click **Save**

### Step 4: Add Workflow File
1. Go to **Actions** tab
2. Click **New workflow**
3. Click **set up a workflow yourself**
4. Copy the content from `.github/workflows/deploy.yml` (see below)
5. Click **Commit changes**

## Option 2: Manual Workflow Setup

If you have workflow permissions, manually create the workflow file:

1. Create directory: `.github/workflows/`
2. Create file: `deploy.yml`
3. Copy this content:

```yaml
name: 🚀 Build & Deploy

on:
  push:
    branches: [main, master]

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Pages
        uses: actions/configure-pages@v4
      
      - name: Upload artifact
        uses: actions/upload-pages-artifact@v2
        with:
          path: '.'
      
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v3
```

## Verify Deployment

1. Go to **Settings** → **Pages**
2. Look for the deployment URL: `https://yk445kauod-coder.github.io/egytronic-website`
3. Click the link to view your live site
4. Deployments take 1-2 minutes to propagate

## Troubleshooting

### Pages not showing?
- Check **Settings** → **Pages** is enabled
- Verify branch is set to `master`
- Wait 2-3 minutes for deployment

### Workflow not running?
- Check **Actions** tab for workflow runs
- Verify workflow file is in `.github/workflows/`
- Check branch name matches (main vs master)

### Custom Domain?
1. Go to **Settings** → **Pages**
2. Under "Custom domain", enter your domain
3. Add DNS records as instructed
4. Check "Enforce HTTPS"

## Next Steps

✅ Your website is now live!

- **URL**: https://yk445kauod-coder.github.io/egytronic-website
- **Auto-deploy**: Every push to `master` triggers deployment
- **Build time**: 1-2 minutes
- **Status**: Check **Actions** tab for workflow runs

## Resources

- [GitHub Pages Docs](https://docs.github.com/en/pages)
- [GitHub Actions Docs](https://docs.github.com/en/actions)
- [Deploy to Pages Action](https://github.com/actions/deploy-pages)

---

**Strategy Before the Pixels** 🇪🇬
