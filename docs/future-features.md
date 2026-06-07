# Future Features

## Contact Form
- Add a contact form so visitors can reach Jack directly from the site
- Options:
  - **Resend** (preferred) - requires adding a Vercel serverless function (`/api/contact.js`), Resend API key as env var. Full control, no third-party form limits
  - **Formspree/Web3Forms** - simpler setup (just a form action URL), but requires a separate account and has submission limits on free tiers
  - **Mailto link** - zero maintenance fallback, opens user's email client

## Custom Domain
- Point `jackbaruch.com` to Vercel via Vercel dashboard > Settings > Domains
- Update DNS records at current registrar

## SEO Enhancements
- Open Graph meta tags for social sharing (title, description, book cover image)
- Twitter card meta tags
- Structured data (JSON-LD) for the book and author

## Analytics
- Add Vercel Analytics or a lightweight alternative (Plausible, Umami)
- Track Amazon link clicks

## Image Optimization
- Download book cover and author photo locally instead of relying on Squarespace CDN
- Convert to WebP with fallbacks
- Add proper `srcset` for responsive images

## Events/Speaking Section
- Section for upcoming talks or discussion-based gatherings
- Could pull from a simple JSON file or CMS

## Press/Media Section
- Collect and display any press coverage or interviews
