# MontiTech Website

Professional Shopify App & Store Development website.

## 🚀 Quick Deploy to Vercel

### Option 1: GitHub + Vercel (Recommended)

1. **Push to GitHub:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/montitech-website.git
   git push -u origin main
   ```

2. **Deploy on Vercel:**
   - Go to [vercel.com](https://vercel.com)
   - Click "New Project"
   - Import your GitHub repository
   - Click "Deploy"

3. **Add Custom Domain:**
   - In Vercel Dashboard → Settings → Domains
   - Add `montitech.de`
   - Update DNS records at your domain provider:
     - Type: `A` → `76.76.21.21`
     - Type: `CNAME` → `cname.vercel-dns.com`

### Option 2: Vercel CLI

```bash
npm i -g vercel
vercel
```

## 📁 Project Structure

```
montitech-website/
├── index.html       # Homepage
├── imprint.html     # Impressum (legal)
├── privacy.html     # Privacy Policy
├── styles.css       # All styles
├── script.js        # Animations & interactions
├── favicon.svg      # Site icon
├── vercel.json      # Vercel configuration
└── README.md        # This file
```

## ✏️ Customization

- **Email:** Change `contact@montitech.de` in all HTML files
- **Colors:** Edit CSS variables in `styles.css`
- **Content:** Edit text directly in HTML files
- **Stats:** Update numbers in `index.html`

## 📧 Contact Setup

The contact button uses `mailto:`. For a contact form, consider:
- [Formspree](https://formspree.io)
- [Netlify Forms](https://www.netlify.com/products/forms/)
- Custom backend

## 📜 License

© 2025 MontiTech - Thomas Kiene
