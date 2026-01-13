# Deployment Guide

## Quick Start - Deploy to Vercel

### Step 1: Initialize Git Repository

Open your terminal in this directory and run:

```bash
# Initialize git repository
git init

# Add all files
git add .

# Create initial commit
git commit -m "Initial commit: VINCULO Wikifarmer proposal site"
```

### Step 2: Create GitHub Repository

1. Go to [GitHub](https://github.com) and create a new repository
2. Name it something like `vinculo-wikifarmer` or `wikifarmer-proposal`
3. **Don't** initialize it with a README (we already have one)
4. Copy the repository URL (e.g., `https://github.com/yourusername/vinculo-wikifarmer.git`)

### Step 3: Push to GitHub

```bash
# Add remote repository
git remote add origin https://github.com/yourusername/vinculo-wikifarmer.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### Step 4: Deploy to Vercel

1. Go to [vercel.com](https://vercel.com)
2. Sign in with your GitHub account
3. Click **"New Project"**
4. Import your repository (`vinculo-wikifarmer`)
5. Vercel will auto-detect the settings:
   - **Framework Preset:** Other
   - **Root Directory:** `./`
   - **Build Command:** (leave empty)
   - **Output Directory:** (leave empty)
6. Click **"Deploy"**

Your site will be live in about 30 seconds! 🎉

### Step 5: Custom Domain (Optional)

After deployment:
1. Go to your project settings in Vercel
2. Click on **"Domains"**
3. Add your custom domain
4. Follow the DNS configuration instructions

## File Structure

```
.
├── index.html          # Main HTML file (entry point)
├── README.md          # Project documentation
├── DEPLOYMENT.md      # This file
├── .gitignore         # Git ignore rules
└── vercel.json        # Vercel configuration
```

## Notes

- The site is a static HTML file, so no build process is needed
- All assets (fonts, styles, scripts) are either inline or loaded from CDNs
- The logo is embedded as SVG, so no image files are required
- Vercel will automatically serve `index.html` as the root page

## Troubleshooting

**Issue:** Site shows 404 error
- **Solution:** Make sure `index.html` is in the root directory

**Issue:** Logo not showing
- **Solution:** The logo is embedded as SVG, so it should always work. Check browser console for errors.

**Issue:** Styles not loading
- **Solution:** All styles are inline in the HTML file, so this shouldn't happen. Clear browser cache.

## Support

For issues or questions, contact: elena@kaizenconsult.es

