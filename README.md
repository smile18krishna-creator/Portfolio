# Krishna Ananth. R — Portfolio

A responsive personal portfolio built with HTML, CSS, JavaScript, and WebGL. It presents my profile, skills, services, selected work, and contact options.

**Live site:** [krishnaportfolioforme01.netlify.app](https://krishnaportfolioforme01.netlify.app/)

**Source:** [github.com/smile18krishna-creator/Portfolio](https://github.com/smile18krishna-creator/Portfolio)

## Features

- Responsive single-page layout with mobile navigation
- Dark and light themes
- Keyboard-accessible navigation and contact dialog
- Reduced-motion support and background animation pause behavior
- Skills and a project case study with live and source links
- Downloadable resume and contact form with in-page success/error feedback
- Search metadata, social sharing image, structured data, sitemap, and robots rules
- Custom 404 page and static Vercel deployment configuration

## Stack

- HTML5, CSS3, and vanilla JavaScript
- WebGL for the animated background
- Font Awesome icons
- Vercel-compatible static hosting (no build step)

## Run locally

Python 3 is sufficient; no package installation is required.

```powershell
python -m http.server 4173
```

Visit `http://localhost:4173`.

## Deploy to Vercel

1. Import this GitHub repository into Vercel.
2. Select **Other** as the framework preset.
3. Leave the build command empty and use the repository root as the output.
4. Deploy.

The site includes a `vercel.json` for clean URLs, security headers, and short-lived caching with stale revalidation for static assets. Vercel serves `404.html` for missing routes.

## After connecting a custom domain

Update the canonical URL, Open Graph/Twitter image URLs, JSON-LD `url`, `robots.txt`, and `sitemap.xml` in `index.html`, `robots.txt`, and `sitemap.xml` to match the final public domain. The current metadata uses the existing Netlify deployment as its canonical site.

Enable **Vercel Web Analytics** from the project’s Vercel dashboard if analytics are desired. Analytics are not enabled by default.

Run a Lighthouse audit after deployment and verify the site at mobile (320px/375px), tablet (768px), and desktop (1280px+) widths. Check both themes, keyboard-only navigation, reduced-motion settings, the contact form, and external asset URLs before sharing the site.

## Contact form

The contact dialog submits to FormSubmit using its AJAX endpoint, with FormSubmit’s spam protection enabled. The site displays a success message or an email fallback if submission fails. FormSubmit may require confirming the recipient email address before the first message is delivered. No private API keys or server-side credentials are stored in this repository.

## Add more work

Only the portfolio itself is listed as a project until additional project details and public URLs are available. Add verified project outcomes, demo/repository links, approved testimonials, and professional profile links to the page when ready.

## Repository layout

```text
.
├── 404.html
├── index.html
├── robots.txt
├── sitemap.xml
├── vercel.json
└── assets/
    ├── documents/
    ├── images/
    └── video/
```

## Contact

- Email: [smile18krishna@gmail.com](mailto:smile18krishna@gmail.com)
- WhatsApp: [+91 93618 01029](https://wa.me/919361801029)
- GitHub: [smile18krishna-creator](https://github.com/smile18krishna-creator)
