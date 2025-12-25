# House of Shudda - Local Setup & Deployment Guide

## 📋 Prerequisites

Before you begin, ensure you have:

- **Node.js 16+** - Download from https://nodejs.org/
- **Git** - Download from https://git-scm.com/
- **Text Editor** - VS Code recommended (https://code.visualstudio.com/)
- **Terminal/Command Line** - Mac: Terminal.app | Windows: PowerShell | Linux: Any terminal
- **GitHub Account** - For repository management
- **Netlify Account** - Free at https://netlify.com (for deployment)

## 🚀 Quick Start (5 Minutes)

### 1. Clone Repository

```bash
# Copy the HTTPS URL from GitHub
# Then run:
git clone https://github.com/yourusername/house-of-shudda.git
cd house-of-shudda
```

### 2. Install Dependencies

```bash
npm install
# This installs all packages from package.json
```

### 3. Start Development Server

```bash
npm run dev
# Server starts at http://localhost:8000
```

### 4. Open in Browser

Visit: **http://localhost:8000**

You should see the House of Shudda homepage with all sections visible.

---

## 💻 Development Workflow

### Making Changes

1. **Edit files** in `src/` directory
2. **Save** (Ctrl+S or Cmd+S)
3. **Browser auto-refreshes** (live reload enabled)
4. **Test your changes** in browser

### File Structure for Development

```
src/
├── index.html              ← Edit homepage here
├── pages/
│   ├── shop.html          ← Edit shop page
│   ├── about.html         ← Edit about page
│   ├── products/          ← Product pages
│   │   ├── multifloral-raw-honey.html
│   │   └── ...
│   └── blog/              ← Blog articles
│       ├── raw-vs-processed.html
│       └── ...
├── css/
│   ├── main.css           ← Global styles
│   ├── components.css     ← Reusable components
│   ├── responsive.css     ← Mobile styles
│   └── accessibility.css  ← WCAG compliance
├── js/
│   ├── main.js            ← Core JS
│   ├── faq.js             ← FAQ logic
│   ├── cart.js            ← Shopping cart
│   └── analytics.js       ← GA4 tracking
└── data/
    ├── products.json      ← Product data
    └── blog-posts.json    ← Blog metadata
```

### Common Development Tasks

#### Edit Homepage Content

1. Open: `src/index.html`
2. Find section you want to edit
3. Update text/HTML
4. Save (auto-refresh in browser)

#### Add New Product Page

1. Copy: `src/pages/products/multifloral-raw-honey.html`
2. Rename to your product: `your-product-name.html`
3. Update:
   - Meta title & description
   - H1 (product name)
   - Product image (emoji or image path)
   - Description, price, benefits
   - FAQs specific to product
4. Add product to `src/data/products.json`
5. Link from `src/pages/shop.html`

#### Write New Blog Article

1. Create: `src/pages/blog/your-slug-name.html`
2. Copy from existing: `src/pages/blog/raw-vs-processed.html`
3. Update:
   - Meta tags (title, description, keywords)
   - H1 (blog title)
   - Blog content (1,500-2,000 words)
   - Internal links to products/pages
   - Author info
   - Publish date
4. Update: `src/data/blog-posts.json`
5. Update: `src/pages/blog/index.html` to include new article

---

## 🧪 Testing Before Deployment

### Run All Tests

```bash
npm test
```

### Test SEO

```bash
npm run test:seo
# Checks:
# - Meta tags on all pages
# - Heading hierarchy (H1→H2→H3)
# - Image alt text
# - Schema markup
# - Internal links
```

### Test Accessibility (WCAG 2.1 AA)

```bash
npm run test:a11y
# Checks:
# - Color contrast (4.5:1 ratio)
# - Keyboard navigation
# - Screen reader compatibility
# - Focus indicators
```

### Test Performance

```bash
npm run test:performance
# Checks:
# - Page load speed (target: <3 seconds)
# - Core Web Vitals
# - Image optimization
# - CSS/JS bundle sizes
```

### Manual Testing Checklist

Before deployment, manually test:

- [ ] **Homepage** - All sections visible, CTAs work
- [ ] **Product pages** - Images load, prices display, "Add to Cart" clickable
- [ ] **Blog articles** - Text readable, internal links work
- [ ] **Navigation** - All links go to correct pages
- [ ] **Mobile** - Test on phone (Chrome DevTools mobile view)
- [ ] **Forms** - Contact form, newsletter signup functional
- [ ] **Links** - No broken internal links
- [ ] **Images** - All images display correctly
- [ ] **Fonts** - Typography loads correctly
- [ ] **Colors** - No color contrast issues

---

## 🔍 SEO Validation

### Before Publishing Any Page:

1. **Meta Title** (50-60 chars, keyword-rich)
   ```html
   <title>Keyword | Main Topic | House of Shudda</title>
   ```

2. **Meta Description** (150-160 chars)
   ```html
   <meta name="description" content="Your description here...">
   ```

3. **H1 Tag** (1 per page, main target keyword)
   ```html
   <h1>Main Keyword in Natural Sentence</h1>
   ```

4. **Image Alt Text** (descriptive, 5-15 words)
   ```html
   <img src="image.jpg" alt="Descriptive alt text here">
   ```

5. **Internal Links** (3-5 per page minimum)
   ```html
   <a href="/pages/related-page.html">Anchor text with keyword</a>
   ```

6. **Schema Markup** (for rich snippets)
   ```html
   <script type="application/ld+json">
   {
     "@context": "https://schema.org",
     "@type": "Product",
     "name": "Product Name",
     "price": "699"
   }
   </script>
   ```

### SEO Checklist Before Deploying

- [ ] Unique meta title on every page
- [ ] Unique meta description on every page
- [ ] H1 tag optimized for target keyword
- [ ] H2-H3 hierarchy is proper (no skipping levels)
- [ ] Image alt text is descriptive
- [ ] Internal links to related pages
- [ ] No broken links (internal or external)
- [ ] Canonical tags to prevent duplicates
- [ ] Mobile responsive (no layout issues)
- [ ] Page loads in <3 seconds
- [ ] Open Graph tags for social sharing
- [ ] Schema markup for rich snippets

---

## 📊 Analytics Setup

Before deploying to production:

### 1. Create Google Analytics 4 Account

1. Visit: https://analytics.google.com/
2. Create new property for houseofshudda.com
3. Copy your **Measurement ID** (format: G-XXXXXXXX)

### 2. Add to Website

Update `src/js/analytics.js`:

```javascript
// Replace PLACEHOLDER with your Measurement ID
const GA_ID = 'G-XXXXXXXX';

// Add Google Analytics script
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXX');
</script>
```

### 3. Verify Installation

1. Deploy to production (see below)
2. Visit houseofshudda.com
3. Go to Analytics → Realtime
4. You should see "1 Active Users" while browsing

### 4. Set Up Conversion Tracking

Add event tracking in `src/js/analytics.js`:

```javascript
// Track "Add to Cart"
function trackAddToCart(productId, productName, price) {
  gtag('event', 'add_to_cart', {
    items: [{
      item_id: productId,
      item_name: productName,
      price: price
    }]
  });
}

// Track "View Product"
function trackViewProduct(productId, productName) {
  gtag('event', 'view_item', {
    items: [{
      item_id: productId,
      item_name: productName
    }]
  });
}

// Track "Purchase"
function trackPurchase(orderId, totalValue, items) {
  gtag('event', 'purchase', {
    transaction_id: orderId,
    value: totalValue,
    items: items
  });
}
```

---

## 🚀 Deployment to Production

### Option 1: Netlify (Recommended - Free)

#### Step 1: Create Netlify Account
1. Visit https://netlify.com
2. Sign up with GitHub
3. Click "New site from Git"

#### Step 2: Connect GitHub Repository
1. Choose "GitHub"
2. Authorize Netlify
3. Select: `yourusername/house-of-shudda`
4. Click "Deploy Site"

#### Step 3: Auto Deployment (One-Time Setup)
- Every time you push to `main` branch, Netlify auto-deploys
- No manual deployment needed
- Builds typically take 2-3 minutes

#### Step 4: Custom Domain Setup
1. In Netlify dashboard → Domain settings
2. Add custom domain: `houseofshudda.com`
3. Follow DNS instructions
4. Add SSL certificate (automatic, free)

#### Step 5: Environment Variables (if needed)
1. Dashboard → Site settings → Build & deploy → Environment
2. Add variables:
   - `STRIPE_PUBLIC_KEY=pk_live_...`
   - `GA_ID=G-...`

### Option 2: Manual Deployment via Netlify CLI

```bash
# Install Netlify CLI (one-time)
npm install -g netlify-cli

# Login to Netlify
netlify login

# Deploy to production
netlify deploy --prod

# Check deployment
netlify deploy --prod --message "Release v1.0.0"
```

### Option 3: Vercel (Alternative)

```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
vercel --prod

# Domain setup via vercel.com dashboard
```

### Option 4: AWS S3 + CloudFront

```bash
# Setup AWS credentials
aws configure

# Sync files to S3
aws s3 sync src/ s3://houseofshudda-prod/

# Invalidate CloudFront cache
aws cloudfront create-invalidation \
  --distribution-id E123ABC456 \
  --paths "/*"
```

---

## ✅ Verification Checklist - Pre-Production

Before your site goes live:

### Technical
- [ ] All pages render without errors
- [ ] No console errors (F12 → Console tab)
- [ ] Mobile responsive (test on actual phone)
- [ ] All images load (no 404s)
- [ ] All links work (internal and external)
- [ ] Forms submit successfully
- [ ] Analytics code installed
- [ ] SSL certificate active (green lock icon)
- [ ] Meta tags correct on all pages
- [ ] Schema markup valid (Google Rich Results)

### Content
- [ ] Spelling/grammar checked throughout
- [ ] No placeholder text remaining
- [ ] Prices accurate and up-to-date
- [ ] Product descriptions complete
- [ ] Contact info correct
- [ ] Social media links valid
- [ ] Blog articles fully written
- [ ] Customer testimonials authentic

### Performance
- [ ] Homepage loads <3 seconds
- [ ] Lighthouse score 85+
- [ ] No layout shift (CLS <0.1)
- [ ] Images optimized (<200KB each)
- [ ] CSS/JS minified

### SEO
- [ ] Google Search Console connected
- [ ] Sitemap.xml submitted
- [ ] robots.txt configured
- [ ] Canonical tags present
- [ ] Internal linking strategy implemented
- [ ] Keyword research completed
- [ ] Meta titles unique per page
- [ ] Meta descriptions unique per page

### Security
- [ ] HTTPS enabled (not HTTP)
- [ ] No sensitive data in frontend code
- [ ] CSP headers configured
- [ ] No hardcoded API keys
- [ ] Environment variables secure

---

## 🔄 Post-Deployment

### Monitor Performance

```bash
# Weekly performance check
npm run test:performance

# Daily traffic monitoring
# Visit Google Analytics → Real-time → Overview
```

### Regular Maintenance

**Weekly:**
- [ ] Check analytics for traffic trends
- [ ] Monitor error logs
- [ ] Verify all CTAs work

**Monthly:**
- [ ] Publish 2 new blog articles
- [ ] Update product inventory
- [ ] A/B test CTAs (button color, copy, position)
- [ ] Optimize images based on real user data

**Quarterly:**
- [ ] Review SEO rankings
- [ ] Audit internal links
- [ ] Security update check
- [ ] Performance optimization
- [ ] Content strategy review

### Continuous Improvement

1. **Monitor Analytics**
   - Which pages get most traffic?
   - Which products convert best?
   - Where do visitors drop off?

2. **A/B Test CTAs**
   ```html
   <!-- Test different button copy -->
   <!-- Version A: "Add to Cart" -->
   <!-- Version B: "Buy Now" -->
   <!-- Track which converts higher -->
   ```

3. **Improve Product Pages**
   - Add more reviews
   - Add video testimonials
   - Add usage examples
   - Add comparison charts

4. **Expand Blog Content**
   - Target new keywords monthly
   - Internal link new blog posts
   - Update old articles with new data
   - Add video content

---

## 📞 Troubleshooting

### Issue: Site won't load locally
```bash
# Solution:
npm install
npm run dev
# If still fails, clear npm cache:
npm cache clean --force
npm install
```

### Issue: Images not showing
```
Check:
1. Image path is correct: src/images/image-name.jpg
2. File name matches (case-sensitive on Linux)
3. Image file exists in public/images/ folder
4. File size <500KB
```

### Issue: Styles not applying
```
Check:
1. CSS file is linked in HTML: <link rel="stylesheet" href="../css/main.css">
2. CSS syntax is correct (no missing semicolons)
3. Browser cache cleared (Ctrl+Shift+R or Cmd+Shift+R)
4. Specificity issue (use !important as last resort)
```

### Issue: JavaScript errors
```
Check:
1. Open DevTools (F12)
2. Go to Console tab
3. Fix errors listed there
4. Reload page
5. Verify functionality works
```

### Issue: Deployment failed
```
Check netlify.toml:
1. publish = "src" (correct directory)
2. command = "npm run build" (if you have build step)
3. Ensure package.json is in root directory
4. Check build logs in Netlify dashboard
```

---

## 🎓 Learning Resources

- **Web Development:** https://developer.mozilla.org/
- **HTML/CSS:** https://www.w3schools.com/
- **SEO Best Practices:** https://support.google.com/webmasters
- **Analytics:** https://support.google.com/analytics
- **Netlify Docs:** https://docs.netlify.com/
- **Git Tutorial:** https://git-scm.com/book/en/v2

---

## 📝 Version History

- **v1.0.0** (Dec 2025) - Initial release
  - Homepage with all sections
  - 6 product pages
  - 3 blog articles
  - Full responsive design
  - SEO optimization
  - Analytics integration

---

## 🤝 Support

For issues or questions:
- **GitHub Issues:** https://github.com/yourusername/house-of-shudda/issues
- **Email:** support@houseofshudda.com
- **Documentation:** See `/docs` folder

---

**Last Updated:** December 2025  
**Status:** Production Ready ✅
