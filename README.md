# تفصیل ستاره کنب مجالس – moderncurtainsarabia.com

Static website for **تفصیل ستاره کنب مجالس** (curtain & majlis tailoring), Riyadh.
The business name matches the Google Business Profile name exactly: تفصیل ستاره کنب مجالس. If the profile name is ever corrected, change NAME_AR everywhere at the same time.

- Website: https://moderncurtainsarabia.com
- Email: info@moderncurtainsarabia.com
- Phone / WhatsApp: 054 155 0019 (+966 54 155 0019)
- Address: RQGJ+6M4, Riyadh 13253 (Google Maps: https://maps.app.goo.gl/42nZPgmZyGDMsNBv5)
- Hours: daily 09:00–23:30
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
- The quote form opens WhatsApp (966541550019) with the customer's details already filled in.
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
