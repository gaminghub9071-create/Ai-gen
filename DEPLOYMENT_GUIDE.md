# AI Image Generator - Deployment & Monetization Guide

## Part 1: Publishing to a Custom Domain

### Option A: Deploy to Vercel (Recommended)

#### Step 1: Prepare Your Project
```bash
# The project is already built in /mnt/okcomputer/output/app/dist
# You'll need to push the source code to GitHub first
```

#### Step 2: Push to GitHub
1. Create a new repository on GitHub
2. Initialize git in your project folder:
```bash
cd /mnt/okcomputer/output/app
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/ai-image-generator.git
git push -u origin main
```

#### Step 3: Deploy on Vercel
1. Go to [vercel.com](https://vercel.com) and sign up
2. Click "Add New Project"
3. Import your GitHub repository
4. Vercel will auto-detect it's a Vite/React project
5. Click "Deploy"
6. Your site will be live in seconds!

#### Step 4: Connect Custom Domain
1. In Vercel dashboard, go to your project
2. Click "Settings" → "Domains"
3. Add your domain (e.g., `aigen.com`)
4. Follow DNS configuration instructions
5. Vercel provides free SSL automatically

---

### Option B: Deploy to Netlify

#### Step 1: Drag & Drop Deploy
1. Go to [netlify.com](https://netlify.com)
2. Drag the `dist` folder to the deploy area
3. Site goes live instantly!

#### Step 2: Connect Custom Domain
1. Go to Site Settings → Domain Management
2. Add custom domain
3. Update DNS records at your registrar

---

### Option C: Deploy to Cloudflare Pages

1. Go to [dash.cloudflare.com](https://dash.cloudflare.com)
2. Go to Pages → Create a project
3. Connect GitHub repository
4. Build settings:
   - Build command: `npm run build`
   - Build output directory: `dist`
5. Deploy!

---

## Part 2: Running Ads on Your Website

### Ad Platform Options

#### 1. Google AdSense (Best for Beginners)

**Setup Steps:**
1. Go to [google.com/adsense](https://google.com/adsense)
2. Sign up with your Google account
3. Add your website URL
4. Wait for approval (1-2 weeks)
5. Once approved, get your ad code

**Implementation in React:**

Install react-google-ad:
```bash
npm install react-google-ad
```

Create an Ad component:
```tsx
// src/components/AdBanner.tsx
import { useEffect } from 'react';

export function AdBanner({ slot, style = {} }: { slot: string; style?: React.CSSProperties }) {
  useEffect(() => {
    try {
      (window as any).adsbygoogle = (window as any).adsbygoogle || [];
      (window as any).adsbygoogle.push({});
    } catch (e) {
      console.error('AdSense error:', e);
    }
  }, []);

  return (
    <ins
      className="adsbygoogle"
      style={{ display: 'block', ...style }}
      data-ad-client="ca-pub-YOUR_PUBLISHER_ID"
      data-ad-slot={slot}
      data-ad-format="auto"
      data-full-width-responsive="true"
    />
  );
}
```

Add to index.html head:
```html
<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-YOUR_PUBLISHER_ID" crossorigin="anonymous"></script>
```

**Best Ad Placements:**
- Below hero section
- Sidebar on creation workbench
- Between gallery items
- Footer area

---

#### 2. Carbon Ads (Design/Creative Focused)

Good for design/creative tools. Higher CPM than AdSense.

1. Apply at [carbonads.net](https://carbonads.net)
2. Once approved, implement their script

---

#### 3. Affiliate Marketing (Higher Earnings Potential)

**AI Tool Affiliates:**
- **Midjourney Affiliate** - 20% recurring commission
- **DALL-E/OpenAI** - API referral program
- **Adobe Creative Cloud** - 85% first month commission
- **Canva Pro** - Up to $36 per signup
- **Figma** - $20 per paid signup

**Implementation:**
```tsx
// Add affiliate banners in strategic locations
<a href="https://midjourney.com?ref=YOUR_ID" target="_blank" rel="noopener">
  <img src="/affiliate/midjourney-banner.jpg" alt="Try Midjourney" />
</a>
```

---

#### 4. Freemium Model (Recommended for AI Tools)

Instead of ads, consider:

**Credit System:**
- Free users: 10 credits/day
- Watch ad = +5 credits
- Upgrade for unlimited

**Implementation:**
```tsx
// Add reward ad integration
const watchAdForCredits = async () => {
  // Show rewarded video ad
  // Add credits after completion
  await addCredits(5);
};
```

---

## Part 3: Complete Monetization Strategy

### Revenue Streams

| Method | Difficulty | Earnings Potential | Best For |
|--------|-----------|-------------------|----------|
| Google AdSense | Easy | $1-10 per 1000 views | High traffic |
| Affiliate Marketing | Medium | $50-500 per sale | Targeted audience |
| Freemium Subscriptions | Hard | $10-50/month per user | Loyal users |
| Sponsored Content | Medium | $100-1000 per post | Established site |
| API Access | Hard | $0.01-0.10 per request | Developers |

### Recommended Strategy for AI Image Generator:

1. **Phase 1 (Launch):**
   - Add Google AdSense
   - Affiliate links to AI tools
   - Focus on user growth

2. **Phase 2 (1000+ users):**
   - Introduce credit system
   - Premium subscriptions
   - Remove ads for paid users

3. **Phase 3 (Scale):**
   - API monetization
   - White-label solutions
   - Enterprise plans

---

## Part 4: Marketing Your Website

### Free Marketing Channels

1. **Product Hunt Launch**
   - Create account at producthunt.com
   - Prepare launch assets
   - Launch on Tuesday/Wednesday

2. **Reddit Communities**
   - r/artificial
   - r/StableDiffusion
   - r/midjourney
   - r/webdev

3. **Twitter/X**
   - Share generated images
   - Use hashtags: #AIArt #ImageGenerator #AItools
   - Engage with AI community

4. **YouTube Tutorials**
   - Create "How to use" videos
   - Showcase best generations

5. **SEO Optimization**
   - Add meta tags
   - Create blog content
   - Target keywords: "free AI image generator", "AI art creator"

### Paid Advertising

1. **Google Ads**
   - Target: "AI image generator", "create AI art"
   - Budget: $10-50/day to start

2. **Facebook/Instagram Ads**
   - Showcase generated images
   - Target creative professionals

3. **Twitter Ads**
   - Promote tweets with generated art
   - Target AI/tech audience

---

## Quick Start Checklist

- [ ] Deploy to Vercel/Netlify
- [ ] Connect custom domain
- [ ] Sign up for Google AdSense
- [ ] Join affiliate programs (Midjourney, Adobe)
- [ ] Add Google Analytics
- [ ] Create social media accounts
- [ ] Prepare Product Hunt launch
- [ ] Set up Stripe for payments (future)

## Estimated Costs

| Item | Monthly Cost |
|------|-------------|
| Domain | $10-15/year |
| Vercel Pro (if needed) | $20/month |
| Google Ads (optional) | $100-500/month |
| **Total** | **$30-535/month** |

## Potential Revenue

| Traffic | AdSense | Affiliates | Total |
|---------|---------|-----------|-------|
| 1,000/mo | $10 | $50 | $60 |
| 10,000/mo | $100 | $300 | $400 |
| 100,000/mo | $1,000 | $2,000 | $3,000 |

---

Need help with any specific step? Let me know!
