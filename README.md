# Modern Curtains Arabia – مودرن كيرتنز أرابيا

Static website for **Modern Curtains Arabia** (تفصيل ستائر ومجالس), Riyadh.

- Website: https://moderncurtainsarabia.com
- Email: info@moderncurtainsarabia.com
- Phone / WhatsApp: 055 695 1073 (+966 55 695 1073)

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
- Photos in `assets/images/gallery/` are placeholders from a previous project. Replace them with
  real curtain and majlis photos and keep the same file names (the names are SEO keywords).

## SEO / indexing checklist
1. Deploy over HTTPS on `moderncurtainsarabia.com` (`.htaccess` forces https + non-www on Apache hosts).
2. Google Search Console → add the **Domain** property and verify with the DNS TXT record.
3. Sitemaps → submit `https://moderncurtainsarabia.com/sitemap.xml`.
4. URL Inspection → request indexing for `/`, `/curtains.html`, `/majalis.html`, `/installation.html`, `/contact.html`.
5. Add the website URL to the Google Business Profile.
6. Test structured data at https://search.google.com/test/rich-results
