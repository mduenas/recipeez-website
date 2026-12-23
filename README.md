# Recipeez Website

The official marketing website for Recipeez - a privacy-first recipe management app for iOS and Android.

## 🌐 Live Site
- **Production**: https://recipeez.app
- **Staging**: https://staging--recipeez.netlify.app (if configured)

## 🚀 Quick Start

### Local Development
```bash
# Clone the repository
git clone https://github.com/mduenas/recipeez-website.git
cd recipeez-website

# Install dependencies (needed for Netlify Functions)
npm install

# Static site only (via npm script or Python 3)
npm run serve
# or: python3 -m http.server 8000

# Full local dev with Netlify Functions (requires Netlify CLI & .env)
cp .env.example .env
# Set FIREBASE_SERVICE_ACCOUNT_BASE64 in .env
npm run dev

# Open http://localhost:8000 (static) or http://localhost:8888 (netlify dev)
```

### Environment Variables
Copy `.env.example` to `.env` for local development with Netlify Functions, or configure in Netlify Dashboard (Site settings → Environment variables):

- `FIREBASE_SERVICE_ACCOUNT_BASE64` — Base64-encoded Firebase Admin SDK service account JSON used by `netlify/functions/trending-recipes.js` to fetch public recipes from Firestore.
  ```bash
  base64 -i path/to/service-account.json | tr -d '\n'
  ```

### Deploy to Netlify
1. Connect your Git repository to Netlify
2. Build settings are managed via `netlify.toml`:
   - **Build command**: `npm install`
   - **Publish directory**: `.` (root)
   - **Functions directory**: `netlify/functions` (bundled with `esbuild`)
   - **Node version**: `22` (`NODE_VERSION = "22"`)
3. Add `FIREBASE_SERVICE_ACCOUNT_BASE64` in Netlify environment variables
4. Set up custom domain: `recipeez.app`
5. Deploy!

## 📁 Project Structure

```
recipeez-website/
├── index.html                        # Homepage (includes Trending Recipes)
├── features.html                     # Features page
├── privacy.html                      # Privacy policy
├── support.html                      # Support & FAQ
├── pricing.html                      # Pricing plans
├── about.html                        # About page
├── terms.html                        # Terms of Service
├── package.json                      # Dependencies & npm scripts (firebase-admin)
├── netlify.toml                      # Netlify build, redirects, headers & functions config
├── .env.example                      # Environment variable template
├── README.md                         # This file
├── .well-known/                      # Mobile deep linking verification files
│   ├── apple-app-site-association    # iOS Universal Links
│   ├── assetlinks.json               # Android App Links
│   └── README.md                     # Deep linking setup instructions
├── netlify/
│   └── functions/
│       └── trending-recipes.js       # Serverless function for /api/trending-recipes
└── assets/
    ├── css/
    │   └── style.css                 # Main stylesheet
    ├── js/
    │   └── main.js                   # JavaScript functionality & trending recipes UI
    └── images/                       # Images and assets
        ├── app-mockup.png
        ├── screenshot-discover.png
        ├── screenshot-home.png
        └── placeholder.md
```

## 🎨 Design System

### Colors
- **Primary Brown**: `#6B4C39` - Headers, brand elements
- **Secondary Green**: `#4CAF50` - CTAs, actions
- **Accent Red**: `#8B1A1A` - Special elements
- **Cream Background**: `#FFF8F0` - Main background
- **Light Cream**: `#FFFAF5` - Card backgrounds

### Typography
- **Font**: Inter (Google Fonts)
- **Headings**: 600-700 weight
- **Body**: 400-500 weight
- **Scale**: Responsive clamp() functions

### Layout
- **Max Width**: 1200px
- **Grid**: CSS Grid with auto-fit minmax
- **Spacing**: CSS custom properties with consistent scale
- **Border Radius**: 8-16px for cards and buttons

## 🔧 Features

### Homepage
- Hero section with app mockups
- Trending recipes grid powered by `/api/trending-recipes` (Firebase Firestore) with recipe detail modal
- Feature grid with icons and descriptions
- Screenshot carousel
- How it works steps
- Benefits section
- Final CTA

### Features Page
- Detailed feature descriptions organized by category
- Coming soon features
- Visual icons and explanations

### Privacy Policy
- Complete privacy policy from app
- User-friendly summary
- Key privacy points highlighted
- Contact information

### Support Page
- FAQ with expandable items
- Contact form
- Quick help cards
- Email support options

### Pricing Page
- Free vs Premium comparison
- Feature comparison table
- Pricing FAQ
- Annual discount highlighting

### About Page
- Company story and mission
- Values and philosophy
- Technology stack
- Development roadmap
- Contact information

### Terms of Service
- Terms of use and license agreement
- Served at `/terms` via Netlify redirect to `terms.html`

## 📱 Mobile Optimization

- Mobile-first responsive design
- Touch-optimized interface
- Hamburger menu for mobile navigation
- Swipe-enabled screenshot carousel
- Optimized images with lazy loading

## ⚡ Performance

- Vanilla HTML/CSS/JS for minimal overhead
- Optimized images with modern formats
- Lazy loading for below-the-fold content
- Minimal JavaScript footprint
- CDN delivery via Netlify

## 🔍 SEO

- Semantic HTML structure
- Meta tags for all pages
- Open Graph tags for social sharing
- Structured data for the app
- Clean URL structure (via Netlify redirects)

## ♿ Accessibility

- WCAG 2.1 AA compliance
- Semantic HTML elements
- Alt text for all images
- Keyboard navigation support
- Screen reader compatible
- High contrast ratios

## 🔐 Security

- HTTPS enforced
- Security headers via Netlify (`X-Frame-Options`, `X-XSS-Protection`, `X-Content-Type-Options`, `Referrer-Policy`)
- Secrets managed via environment variables (`FIREBASE_SERVICE_ACCOUNT_BASE64`, never committed)

## 📊 Analytics

### Placeholder Integration Points
- Google Analytics 4 (commented in main.js)
- Conversion tracking for app downloads
- User behavior tracking
- A/B testing capabilities

### Implementation
```javascript
// Add to main.js when ready
gtag('config', 'GA_MEASUREMENT_ID');
gtag('event', 'download_click', {
  'app_platform': 'ios' // or 'android'
});
```

## 🚀 Deployment

### Netlify Configuration
The `netlify.toml` file includes:
- Build configuration (`command = "npm install"`, `publish = "."`, `functions = "netlify/functions"`)
- Serverless function bundling (`node_bundler = "esbuild"`)
- Redirect rules for clean URLs (`/features`, `/privacy`, `/support`, `/pricing`, `/about`, `/terms`) and `/api/trending-recipes` → `/.netlify/functions/trending-recipes`
- Security headers and cache control
- Build environment settings (`NODE_VERSION = "22"`)

### Manual Deployment
1. Upload files to Netlify drag-and-drop
2. Configure custom domain
3. Enable HTTPS
4. Set up form handling (for contact forms)

### CI/CD Deployment
1. Connect Git repository
2. Auto-deploy on push to main branch
3. Preview deployments for pull requests
4. Instant rollback if needed

## 📝 Content Management

### Updating Content
- Edit HTML files directly for content changes
- CSS variables in `style.css` for design updates
- Add new images to `assets/images/`
- Update pricing in `pricing.html`

### Adding New Pages
1. Create new HTML file following existing template
2. Add to navigation in all pages
3. Update `netlify.toml` redirects if needed
4. Add to sitemap

## 🎯 Browser Support

- Chrome 80+
- Safari 13+
- Firefox 75+
- Edge 80+
- Mobile Safari (iOS 13+)
- Chrome Mobile (Android 7+)

## 🐛 Troubleshooting

### Common Issues

**Fonts not loading**
- Check Google Fonts URL
- Verify internet connection

**Images not displaying**
- Verify image paths (case-sensitive on some servers)
- Check image formats and optimization
- Ensure images exist in assets/images/

**Mobile menu not working**
- Check JavaScript console for errors
- Verify main.js is loaded
- Test JavaScript functionality

**Form submissions not working**
- Configure Netlify form handling
- Add `netlify` attribute to forms
- Check form action and method

### Performance Issues
- Optimize images (WebP format recommended)
- Minimize CSS and JavaScript
- Enable Netlify asset optimization
- Check Lighthouse scores

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test on multiple devices/browsers
5. Submit a pull request

### Code Style
- Use consistent indentation (2 spaces)
- Follow HTML5 semantic standards
- Use CSS custom properties for consistency
- Comment complex JavaScript functions
- Optimize for accessibility

## 📞 Support

- **General Questions**: hello@recipeez.app
- **Technical Issues**: support@recipeez.app
- **Bug Reports**: Create an issue in the repository

## 📄 License

This website code is proprietary to Recipeez. The design and content are protected by copyright.

---

Built with ❤️ for home cooks everywhere.
