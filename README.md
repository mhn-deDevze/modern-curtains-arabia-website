# تفصيل ستائر ومجالس – moderncurtainsarabia.com

Static website for **تفصيل ستائر ومجالس** (curtain & majlis tailoring), Al Arid district (حي العارض), Riyadh.
The business name must match the Google Business Profile name exactly (Arabic ي, not Persian ی).

- Website: https://moderncurtainsarabia.com
- Email: info@moderncurtainsarabia.com
- Phone / WhatsApp: 055 695 1073 (+966 55 695 1073)
- Location: حي العارض، الرياض
- Logo source files: `assets/images/brand/`

## Pages
| File | Content |
|---|---|
| `index.html` | Home page |
| `curtains.html` | Curtain tailoring (تفصيل ستائر) |
| `majalis.html` | Majlis tailoring & upholstery (تفصيل مجالس) |
| `installation.html` | Measuring & installation (تركيب الستائر) |
| `blog.html`, `blog-details-1..3.html` | Blog |
| `contact.html` | Contact & about |
| `privacy.html` | Privacy policy |

The site is plain HTML/CSS/JS with no build step. Upload the repository contents to the
web root of moderncurtainsarabia.com.

## Notes
- The quote form opens WhatsApp (966556951073) with the customer's details already filled in.
- For Google Workspace / Search Console meta-tag verification, paste the
  `google-site-verification` tag where it is marked in the `<head>` of `index.html`.
  A DNS TXT record also works and needs no code change.
- Photos in `assets/images/gallery/` are the business's own work photos, converted to WebP
  (max 1600px) with descriptive SEO file names.

## SEO / indexing checklist
1. Deploy over HTTPS on `moderncurtainsarabia.com` (`.htaccess` forces https + non-www on Apache hosts).
2. Google Search Console → add the **Domain** property and verify with the DNS TXT record.
3. Sitemaps → submit `https://moderncurtainsarabia.com/sitemap.xml`.
4. URL Inspection → request indexing for `/`, `/curtains.html`, `/majalis.html`, `/installation.html`, `/contact.html`.
5. Add the website URL to the Google Business Profile.
6. Test structured data at https://search.google.com/test/rich-results
