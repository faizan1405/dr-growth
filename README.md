# Doctor Digital Packages — Landing Page

Premium dark luxury landing page for Seamless Socials' Doctor Digital Packages offering. Built mobile-first, deploy-ready for Vercel.

## 🚀 Deploy to Vercel (3 minutes)

### Method 1 — GitHub + Vercel (Recommended)

1. **Create a new GitHub repo**
   - Go to [github.com/new](https://github.com/new)
   - Name it: `doctor-digital-packages` (or anything)
   - Set to Public or Private — both work

2. **Push these files to the repo**
   ```bash
   git init
   git add index.html vercel.json README.md
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/doctor-digital-packages.git
   git push -u origin main
   ```

3. **Connect to Vercel**
   - Go to [vercel.com/new](https://vercel.com/new)
   - Click "Import" on your GitHub repo
   - Click "Deploy" — that's it. No build config needed.

4. **Custom domain (optional)**
   - In Vercel dashboard → Settings → Domains
   - Add `doctors.seamlesssocials.in` or your own domain

### Method 2 — Drag & Drop (Fastest)
- Go to [vercel.com/new](https://vercel.com/new)
- Drag the folder containing `index.html` into the upload area
- Done in 30 seconds

## 📁 Files

| File | Purpose |
|------|---------|
| `index.html` | The entire landing page (single file, all CSS + JS inline) |
| `vercel.json` | Vercel config — security headers, clean URLs |
| `README.md` | This file |

## 📱 Mobile-First Features

- Fluid typography using `clamp()` — text scales smoothly from 320px to 1440px+
- Single-column layouts on mobile, multi-column on desktop
- Horizontal scroll on comparison table (with swipe hint)
- Floating WhatsApp button (mobile-priority CTA)
- Touch-optimized tap targets (44px+ minimum)
- Sticky nav with blur backdrop
- Reveal-on-scroll animations
- Reduced-motion support for accessibility

## 🎨 Customization

All design tokens are CSS variables at the top of `<style>`. To change:
- **Brand colors** → edit `--gold`, `--gold-bright`, `--gold-deep`
- **Background tone** → edit `--bg-primary`, `--bg-card`
- **Phone number** → search for `9873721207` (4 places: tel link, WhatsApp links, floating button)
- **Pricing** → search for `30,000` and `50,000`

## 🔧 Tech Stack

- Plain HTML + CSS + vanilla JS (no build step, no dependencies)
- Google Fonts: Playfair Display (display) + Inter (body) + JetBrains Mono (accents)
- Intersection Observer API for scroll animations

## 📞 Contact

Faizan Khan · Founder, Seamless Socials
+91 98737 21207 · Loni, Delhi NCR
