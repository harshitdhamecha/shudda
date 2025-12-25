# CONTRIBUTING.md - Developer Guidelines

## Welcome to House of Shudda Development! 🍯

This document outlines how to contribute to the House of Shudda website project. Whether you're fixing bugs, adding features, or writing content, please follow these guidelines.

---

## Code of Conduct

- Be respectful to all contributors
- Focus on the goal: India's most trusted premium honey brand
- Ask questions in Pull Requests instead of pushing back
- Celebrate each other's contributions

---

## Getting Started

### 1. Fork the Repository
Visit GitHub and fork `house-of-shudda` to your account.

### 2. Clone Your Fork
```bash
git clone https://github.com/YOUR-USERNAME/house-of-shudda.git
cd house-of-shudda
```

### 3. Add Upstream Remote
```bash
git remote add upstream https://github.com/ORIGINAL-OWNER/house-of-shudda.git
```

### 4. Install Dependencies
```bash
npm install
```

### 5. Create Feature Branch
```bash
git checkout -b feature/your-feature-name
```

---

## Development Standards

### HTML Guidelines

**Meta Tags**
- Every page must have unique meta title (50-60 chars)
- Every page must have unique meta description (150-160 chars)
- Title format: `Keyword | Topic | House of Shudda`

```html
<!-- Good -->
<meta name="title" content="Raw Honey vs Processed: Complete Guide | House of Shudda">
<meta name="description" content="Discover why raw honey retains enzymes that processed honey loses. Lab-tested comparison guide.">

<!-- Bad -->
<meta name="title" content="Honey">
<meta name="description" content="We sell honey">
```

**Heading Hierarchy**
- Use ONE H1 per page (for main topic/keyword)
- H2 for major sections
- H3 for subsections
- Never skip heading levels (H1 → H2 → H3, not H1 → H3)

```html
<!-- Good -->
<h1>Raw Honey vs Processed Honey</h1>
<h2>What is Raw Honey?</h2>
<h3>Key Characteristics</h3>
<h3>Health Benefits</h3>
<h2>What is Processed Honey?</h2>

<!-- Bad -->
<h1>Raw Honey vs Processed</h1>
<h3>What is Raw Honey?</h3>  <!-- Skip H2 -->
<h5>Benefits</h5>  <!-- Too deep -->
```

**Alt Text for Images**
- Descriptive (not "image1.jpg")
- Keyword-rich when possible
- 5-15 words
- Never keyword stuff

```html
<!-- Good -->
<img src="multifloral-honey.jpg" alt="Raw multifloral honey in glass jar from ethical beekeepers">

<!-- Bad -->
<img src="honey.jpg" alt="honey honey raw honey pure">
```

**Semantic HTML**
- Use semantic elements: `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`
- Use `<button>` for buttons, not `<div>`
- Use `<form>` for forms
- Use `<label>` with inputs

```html
<!-- Good -->
<form>
  <label for="email">Email:</label>
  <input id="email" type="email" name="email">
  <button type="submit">Subscribe</button>
</form>

<!-- Bad -->
<div class="form">
  <div class="label">Email:</div>
  <input type="text">
  <div class="button" onclick="submit()">Subscribe</div>
</div>
```

### CSS Guidelines

**Naming Convention**
- Use BEM (Block Element Modifier) naming
- Use kebab-case (hyphens, not camelCase)
- Keep selectors specific but not too deep

```css
/* Good */
.product-card {
  padding: 1rem;
}

.product-card__title {
  font-size: 1.2rem;
}

.product-card__title--featured {
  color: var(--gold);
}

.product-card:hover {
  box-shadow: 0 4px 12px rgba(0,0,0,0.2);
}

/* Bad */
.productCard {  /* camelCase */
  padding: 1rem;
}

.product-card .title {  /* Nested, less specific */
  font-size: 1.2rem;
}

.product-card h2 {  /* Element selector in component */
  color: #D4AF37;  /* Hardcoded color */
}
```

**CSS Variables**
- Use CSS variables from design system
- Never hardcode colors
- Keep related variables grouped

```css
/* Good */
.button-primary {
  background: var(--teal);
  color: var(--cream);
  border-radius: var(--radius-base);
}

.button-primary:hover {
  background: var(--warm-brown);
}

/* Bad */
.button-primary {
  background: #2C7A7B;  /* Hardcoded */
  color: #FFF8F0;
  border-radius: 8px;
}
```

**Mobile First**
- Write mobile CSS first
- Add breakpoints for larger screens
- Use `max-width` sparingly

```css
/* Good - Mobile first */
.product-grid {
  grid-template-columns: 1fr;  /* 1 column on mobile */
  gap: 1rem;
}

@media (min-width: 768px) {
  .product-grid {
    grid-template-columns: repeat(2, 1fr);  /* 2 columns on tablet */
  }
}

@media (min-width: 1024px) {
  .product-grid {
    grid-template-columns: repeat(3, 1fr);  /* 3 columns on desktop */
  }
}

/* Bad - Desktop first */
.product-grid {
  grid-template-columns: repeat(3, 1fr);
}

@media (max-width: 768px) {
  .product-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}
```

### JavaScript Guidelines

**Variable Naming**
- Use clear, descriptive names
- Use camelCase
- Avoid single-letter variables except in loops

```javascript
// Good
const maxRetries = 3;
const isValidEmail = validateEmail(email);
const productIds = [];

for (let i = 0; i < items.length; i++) {
  console.log(items[i]);
}

// Bad
const mr = 3;
const valid = true;
const arr = [];

for (let x = 0; x < y.length; x++) {
  console.log(y[x]);
}
```

**Functions**
- One purpose per function
- Return early to avoid nesting
- Use JSDoc comments for complex functions

```javascript
// Good
function formatPrice(price) {
  return `₹${price.toLocaleString('en-IN')}`;
}

function addToCart(product) {
  if (!product.id) return false;
  if (!product.price) return false;
  
  const cart = getCart();
  cart.push(product);
  saveCart(cart);
  return true;
}

// Bad
function doStuff(p) {
  if (p) {
    if (p.id) {
      if (p.price) {
        let c = JSON.parse(localStorage.getItem('cart')) || [];
        c.push(p);
        localStorage.setItem('cart', JSON.stringify(c));
      }
    }
  }
}
```

**ES6+ Features**
- Use `const` and `let`, not `var`
- Use arrow functions `() => {}`
- Use template literals ``${variable}``
- Use destructuring

```javascript
// Good
const handleClick = (e) => {
  e.preventDefault();
  const { productId, quantity } = e.target.dataset;
  const message = `Adding ${quantity} items`;
  console.log(message);
};

// Bad
var handleClick = function(e) {
  e.preventDefault();
  var productId = e.target.getAttribute('data-product-id');
  var message = 'Adding ' + quantity + ' items';
  console.log(message);
};
```

**Accessibility in JavaScript**
- Manage focus for interactive components
- Announce state changes to screen readers
- Support keyboard navigation

```javascript
// Good - Handle Enter key
const handleFormSubmit = (e) => {
  if (e.key === 'Enter') {
    submitForm();
  }
};

// Good - Announce changes
function updateCart(count) {
  const announcement = document.createElement('div');
  announcement.setAttribute('aria-live', 'polite');
  announcement.textContent = `${count} items added to cart`;
  document.body.appendChild(announcement);
}
```

---

## SEO & Content Guidelines

### Blog Article Template

Every blog article should:

1. **Meta Tags**
   - Unique title (50-60 chars with target keyword)
   - Description (150-160 chars with keyword near start)
   - Keywords meta tag

2. **Content Structure**
   - H1: Main topic with primary keyword
   - Introduction: 150-200 words, explain why topic matters
   - H2 sections: 3-5 major sections
   - H3 subsections: Break down H2s
   - Conclusion: Summary and CTA
   - Length: 1,500-2,000 words minimum

3. **Keyword Usage**
   - Primary keyword: Title, H1, first 100 words, conclusion
   - Secondary keywords: H2/H3 headings
   - Natural language, not keyword stuffing
   - LSI keywords: Related terms

4. **Internal Linking**
   - Link to 5-8 related pages/products
   - Use descriptive anchor text
   - First link is most valuable (place strategically)

5. **Formatting**
   - Short paragraphs (2-3 sentences)
   - Bold key terms
   - Use lists for readability
   - Add images with descriptive alt text
   - Use blockquotes for emphasis

```markdown
<!-- Example Blog Structure -->
---
title: Raw Honey vs Processed Honey: Complete Guide
description: Discover why raw honey retains enzymes...
keywords: raw honey benefits, processed honey, difference
---

# Raw Honey vs Processed Honey: The Complete Guide

Raw honey is... [150-200 word introduction]

## What is Raw Honey?

[Detailed section explaining raw honey]

### Key Characteristics

[Subsection details]

## What is Processed Honey?

[Section explaining processing]

## Health Benefits Comparison

[Side-by-side comparison]

## Conclusion

[Summary + CTA linking to products]
```

### Product Page Guidelines

Every product page should include:

1. **Product Meta**
   - Unique title with product name + keywords
   - Description with price and main benefit
   - Product schema markup

2. **Product Information**
   - High-quality image (min 500x500px)
   - Price in ₹
   - Rating and review count
   - Stock status
   - Variants (sizes, flavors)

3. **Detailed Content**
   - Product description (500+ words)
   - Origin & sourcing story
   - Taste profile / characteristics
   - Health benefits (science-backed)
   - How to use / consume ideas
   - Nutritional information
   - Storage instructions

4. **Trust & Social Proof**
   - Customer reviews (min 5)
   - Ratings distribution
   - Trust badges (certifications)
   - Guarantees

5. **SEO Elements**
   - Related products
   - Internal links to blog articles
   - FAQ section (product-specific)
   - Breadcrumb navigation
   - Schema markup

---

## Testing Before Commit

### Checklist Before Pushing

- [ ] Code passes linting: `npm run lint`
- [ ] No console errors (F12 → Console)
- [ ] Mobile responsive (test on phone)
- [ ] All links work
- [ ] Images load correctly
- [ ] Forms functional
- [ ] Accessibility check (Tab navigation works)
- [ ] Color contrast adequate (4.5:1 for normal text)
- [ ] Content spell-checked
- [ ] Meta tags unique
- [ ] H1 present and optimized
- [ ] Alt text on images
- [ ] Page loads under 3 seconds

### Run Tests

```bash
# All tests
npm test

# SEO validation
npm run test:seo

# Accessibility check
npm run test:a11y

# Performance check
npm run test:performance
```

---

## Commit Message Guidelines

### Format
```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Formatting (no code change)
- `refactor`: Code restructuring
- `perf`: Performance improvement
- `test`: Tests
- `ci`: CI/CD

### Examples

```bash
# Good
git commit -m "feat(products): add turmeric honey product page"
git commit -m "fix(navigation): resolve mobile menu toggle bug"
git commit -m "docs(readme): update deployment instructions"
git commit -m "perf(images): optimize hero banner for web"

# Bad
git commit -m "update"
git commit -m "fix stuff"
git commit -m "changes"
```

### Subject Line Rules
- Max 50 characters
- Start with lowercase (unless proper noun)
- Don't end with period
- Use imperative mood ("add" not "added")

---

## Pull Request Process

### 1. Create Feature Branch
```bash
git checkout -b feature/descriptive-name
```

### 2. Make Changes
- Commit frequently with good messages
- Keep commits logical and small
- Push regularly

### 3. Create Pull Request
- Go to GitHub
- Click "New Pull Request"
- Select your branch → main
- Fill in PR description:
  - What changed?
  - Why changed?
  - How to test?
  - Related issues?

### 4. Example PR Description
```markdown
## Description
Added new blog article about raw honey immunity benefits to drive organic traffic to relevant keyword.

## Changes
- Created `src/pages/blog/honey-immunity.html`
- Added 1,800 word article with internal links
- Optimized meta tags for "honey immunity"
- Added schema markup for BlogPosting

## Related Issues
Closes #45 (SEO content calendar)

## Testing
- Verified mobile responsive
- Tested internal links
- Checked accessibility (WCAG 2.1 AA)
- Lighthouse score: 92/100

## Type of Change
- [ ] Bug fix
- [x] New feature
- [ ] Breaking change
```

### 5. Code Review
- Address reviewer comments
- Push fixes to same branch (auto-updates PR)
- Request re-review when ready

### 6. Merge
- Squash commits if needed
- Delete branch after merging
- Verify auto-deployment to staging

---

## Performance & Best Practices

### Image Optimization
```bash
# Optimize all images before committing
npm run optimize-images

# Should result in:
# - JPG compressed (85% quality)
# - PNG with pngquant
# - WebP with fallback
# - Target: <200KB per image
```

### Page Speed
- Target: < 3 seconds load time
- Defer non-critical JavaScript
- Lazy-load below-fold images
- Minify CSS/JS
- Use CDN for static assets

### Accessibility (WCAG 2.1 AA)
- Color contrast 4.5:1 minimum
- All interactive elements keyboard accessible
- Focus indicators visible
- Alt text on images
- Form labels properly associated
- Error messages linked to fields

---

## Resources

- [MDN Web Docs](https://developer.mozilla.org/)
- [Google Web Fundamentals](https://developers.google.com/web)
- [Web.dev](https://web.dev/)
- [A11y Project](https://www.a11yproject.com/)
- [Lighthouse Audits](https://developers.google.com/web/tools/lighthouse)

---

## Questions?

- **For bugs/features:** Create GitHub issue
- **For questions:** Discuss in PR comments
- **For urgent issues:** Contact team lead

---

## Thank You! 🍯

Your contributions help make House of Shudda India's most trusted premium honey brand. We appreciate your effort!

**Happy coding!**
