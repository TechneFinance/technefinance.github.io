# TechneFinance Landing Site — Setup & Customization Guide

## Overview
This is a professional single-page landing site for TechneFinance, built with vanilla HTML, CSS, and JavaScript. It's optimized for GitHub Pages deployment with a custom domain.

## Files
- `index.html` — Main landing page (all HTML, CSS, and JS in one file)
- `CNAME` — GitHub Pages custom domain configuration
- `SETUP.md` — This file

## Customization

### 1. Logo
Replace the SVG placeholder logo in the header with your actual logo file. The placeholder is located near the top of the HTML:

```html
<svg class="logo-img" viewBox="0 0 40 40" ... </svg>
```

To use an image file instead:
```html
<img src="logo.svg" alt="TechneFinance" class="logo-img">
```

### 2. Contact Form
The form uses Formspree.io for email handling (no backend required). To activate it:

1. Go to [formspree.io](https://formspree.io)
2. Sign up and create a new form
3. Replace `YOUR_FORM_ID` in this line with your actual form ID:
   ```html
   <form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   ```

Alternatively, use a different service like:
- **Netlify Forms** (if hosting on Netlify)
- **Basin** (simple alternative to Formspree)
- **EmailJS** (client-side email via JavaScript)

### 3. Social Links
Update the footer LinkedIn links:
```html
<a href="https://linkedin.com/in/YOUR_PROFILE" target="_blank">LinkedIn Personal</a>
<a href="https://linkedin.com/company/technefinance" target="_blank">LinkedIn Company</a>
```

### 4. GitHub Lab Link
The GitHub link already points to `https://github.com/technefinance`. Update if your GitHub organization has a different name.

## Deployment to GitHub Pages

### Step 1: Push to GitHub
```bash
git init
git add .
git commit -m "Initial commit: TechneFinance landing site"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/technefinance-site.git
git push -u origin main
```

### Step 2: Enable GitHub Pages
1. Go to your repository settings
2. Navigate to **Pages** (in the left sidebar)
3. Select **Deploy from a branch**
4. Choose branch: `main`, folder: `/ (root)`
5. Click **Save**

### Step 3: Configure Custom Domain
1. In **Pages** settings, under "Custom domain," enter `technefinance.com`
2. GitHub will create/validate the CNAME file automatically

### Step 4: Update DNS
Configure your domain registrar's DNS to point to GitHub Pages:

**Option A: Using GitHub's nameservers (recommended)**
- Point all NS records to:
  - `ns-1707.awsdns-21.co.uk`
  - `ns-48.awsdns-06.com`
  - `ns-1035.awsdns-31.net`
  - `ns-520.awsdns-00.org`

**Option B: Using A records (if not changing nameservers)**
Add A records pointing to GitHub's IP addresses:
- `185.199.108.153`
- `185.199.109.153`
- `185.199.110.153`
- `185.199.111.153`

And create a CNAME record: `www → technefinance.com`

### Step 5: Enable HTTPS
Once DNS resolves, GitHub Pages will automatically provision an SSL/TLS certificate (this takes a few minutes).

## Mobile Responsiveness
The site is fully responsive across:
- Desktop (1280px+)
- Tablet (769px – 1280px)
- Mobile (up to 768px)
- Small phones (480px and below)

Test using browser DevTools or [Responsive Design Checker](https://responsivedesignchecker.com).

## Browser Compatibility
- Chrome/Edge (all versions)
- Firefox (all versions)
- Safari (11+)
- Mobile browsers (iOS Safari, Chrome Android)

## Performance
- Single HTML file: ~45KB (uncompressed)
- No external JS libraries (CSS animations only)
- Google Fonts (Inter) loaded from CDN
- Optimized for Core Web Vitals

## SEO
The site includes:
- Semantic HTML5 structure
- Meta tags for description and theme color
- Proper heading hierarchy (H1 → H6)
- Accessibility attributes (aria-labels, alt text)

## Accessibility
- WCAG 2.1 AA compliant color contrast
- Keyboard navigation (tab through all links)
- Semantic HTML for screen readers
- Focus indicators on interactive elements

## Customizing Colors & Typography
Edit the CSS variables at the top of the `<style>` block:

```css
:root {
    --navy: #0A1628;
    --slate: #64748B;
    --white: #FFFFFF;
    --gold: #B8945F;
    --light-bg: #F8FAFC;
    --border-light: #E2E8F0;
}
```

Font is **Inter** from Google Fonts (loaded via CDN in the `<head>`).

## Troubleshooting

### Form not sending?
- Verify Formspree form ID is correct
- Check spam folder
- Ensure form fields have `name` attributes

### Custom domain not resolving?
- DNS propagation can take up to 48 hours
- Check DNS propagation at [whatsmydns.net](https://whatsmydns.net)
- Verify CNAME file exists in repository root

### Animations not smooth?
- Ensure hardware acceleration is enabled in browser
- Test on different browsers and devices
- Animations use CSS only (no JS dependencies)

## Analytics & Tracking (Optional)
To add Google Analytics, insert this before `</head>`:

```html
<script async src="https://www.googletagmanager.com/gtag/js?id=G-YOUR_TRACKING_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-YOUR_TRACKING_ID');
</script>
```

---

**Questions or issues?** Contact TechneFinance or check the source code comments in `index.html`.
