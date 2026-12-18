# CLAUDE.md

## Status: winding down

This site (johndaley.me, hosted on GitHub Pages) is being retired. The domain
will **not** be renewed; it expires around **November 2027** (decision made
2026-12-18, roughly 11 months before expiry). Check the registrar for the exact
date.

Do not add features, a sitemap, or anything that makes the site easier to
find. Do **not** add a `robots.txt` that blocks crawlers: Google has to keep
crawling the page to see the `noindex` tag and drop it from results.

## Done

- [x] Added `<meta name="robots" content="noindex, nofollow">` to `index.html` (2026-12-18)
- [x] Removed links to the site from profiles, resume, etc. (per owner)

## Now (optional)

- [ ] Google Search Console: request removal of the URL. This hides it in about
      a day; the `noindex` tag makes it permanent.
- [ ] Check in a few weeks that `site:johndaley.me` on Google returns nothing.
- [ ] Move any email addresses or accounts that use `@johndaley.me`. Whoever
      buys the domain next could receive your password-reset emails.
- [ ] Verify the domain in GitHub settings (Settings → Pages → Verified
      domains) so no one else can claim it on Pages while you still own it.

## About a month before expiry (~October 2027)

Do these steps in this order, so there's never a moment when DNS points at
GitHub Pages without your repo claiming the domain:

1. [ ] At the registrar, delete the DNS records that point at GitHub Pages
       (the A/AAAA records for the apex domain and the `www` CNAME).
2. [ ] Delete the `CNAME` file from this repo and turn off GitHub Pages in the
       repo settings.
3. [ ] Archive or delete this GitHub repo.
4. [ ] Turn off auto-renew at the registrar and let the domain lapse.
