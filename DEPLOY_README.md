# CESMEC Website — Deployment Guide

## Files
- `index.html` — Complete website (single file, ~2000 lines)
- `Light_CESMEC_LOGO.png` — Your logo (place in same folder)

## Deploy to Vercel (Free, < 2 minutes)

### Method 1: Drag & Drop (Easiest)
1. Go to https://vercel.com → Sign up free
2. Click **"Add New Project"** → **"Deploy"**
3. Drag your project folder (containing `index.html` + `Light_CESMEC_LOGO.png`) into the upload zone
4. Click Deploy → Your site goes live in ~30 seconds
5. Set custom domain: `cesmecindia.com` in Vercel settings

### Method 2: GitHub (Recommended for updates)
1. Create a GitHub repo, upload both files
2. Go to vercel.com → Import Git Repository
3. Select your repo → Deploy
4. Future updates: just push to GitHub → auto-deploys

## Customise Before Deploying

### Phone Number (Line ~500)
Search for `9619886348` and replace with your actual number.

### Email (Line ~530)
Replace `tagde.ankeet@gmail.com` with your preferred email.

### WhatsApp Message
Search for `Hi%2C%20I%20want%20to%20discuss%20my%20project` to customise the pre-filled WhatsApp message.

### Budget Rates (Line ~850)
The `rateTable` object holds ₹/sq.ft rates per quality tier. Adjust to current market:
```js
const rateTable = {
  residential: { basic: [1500, 1800], premium: [2000, 2600], luxury: [3200, 4500] },
  commercial:  { basic: [1800, 2200], premium: [2500, 3200], luxury: [3800, 5500] },
  ...
};
```

### Projects Portfolio
The `projects` array (Line ~890) holds all 6 case studies. Add more as:
```js
{
  id: 7, type: 'residential', featured: false,
  emoji: '🏠', name: 'Project Name',
  location: 'Location', area: 'X,XXX sq.ft', value: '₹X Cr', year: '2024',
  problem: '...', solution: '...', outcome: '...'
}
```

## SEO Tips After Deploy
1. Add Google Analytics (replace UA-XXXXXXXX in `<head>`)
2. Submit sitemap to Google Search Console
3. Add schema.org LocalBusiness markup
4. Register on Google Maps with same address

## Conversion Improvements (Next Steps)
- Add Google reCAPTCHA to form
- Connect form to email via Formspree.io (free)
- Add Google Analytics goal tracking for form submissions
- Add Hotjar heatmaps to optimise layout

## Support
Site built for CESMEC Private Limited, Nagpur
CIN: U45309MH2016PTC284547
