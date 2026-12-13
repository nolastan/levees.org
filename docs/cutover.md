# Switching levees.org from WordPress to this site

A checklist for Stan. Nothing here is for Sandy. The goal is that visitors don't
notice: same pages, same addresses, same email.

## Where things stand (checked 2026-12-13)

| | Now | After |
| --- | --- | --- |
| Registrar | Squarespace Domains (the old Google Domains), no DNSSEC | same |
| Name servers | `ns-cloud-c1..c4.googledomains.com` | same |
| `levees.org` A | `151.101.194.159` (Flywheel / Fastly) | the four GitHub Pages addresses below |
| `levees.org` AAAA | none | the four GitHub Pages IPv6 addresses below |
| `www.levees.org` | CNAME `levees.org.` | CNAME `nolastan.github.io.` |
| `learn.levees.org` | CNAME `nolastan.github.io.` | deleted |
| MX | `10 mx1.improvmx.com`, `20 mx2.improvmx.com` | **unchanged** |
| TXT `levees.org` | SPF `v=spf1 include:spf.improvmx.com ~all`, `google-site-verification=…` | **unchanged** |
| TXT `_dmarc` | `v=DMARC1; p=none;` | **unchanged** |

All 1,723 addresses in WordPress's sitemaps return the same page on the new site.
Feeds, author pages and old sitemap addresses are covered too (see the pull request
that added this file). Media-library files that no page links to are not on the new
site yet: see issue #5.

GitHub Pages addresses (the same ones `learn.levees.org` resolves to today):

```
A     185.199.108.153   185.199.109.153   185.199.110.153   185.199.111.153
AAAA  2606:50c0:8000::153   2606:50c0:8001::153   2606:50c0:8002::153   2606:50c0:8003::153
```

## A day or more before

- [ ] Merge the cutover pull request. It's safe early: the site keeps serving on
      `learn.levees.org` until the Pages setting changes. (With GitHub Actions
      publishing, GitHub ignores the `CNAME` file; it only records the domain.)
- [ ] Verify the domain for GitHub Pages: github.com → Settings → Pages →
      **Add a domain** → `levees.org`. Add the `_github-pages-challenge-nolastan`
      TXT record it gives you, then click Verify. This stops anyone else from
      pointing a GitHub Pages site at levees.org or its subdomains.
- [ ] If the DNS panel lets you, lower the TTL of the `levees.org` A record and the
      `www` CNAME to 5 minutes, so the switch (and a rollback) spreads quickly.
- [ ] Download a fresh full backup from Flywheel and keep the Flywheel plan for about
      a month as a fallback. Note the site's Flywheel temporary address.
- [ ] Decide what to do about issue #5 (media-library files no page links to).
- [ ] Tell Sandy not to ask for changes during the switch (an hour is plenty).

## The switch (pick a quiet evening)

Do these back to back, in this order. Changing the Pages setting first means
nobody lands on a GitHub error page: `levees.org` keeps showing WordPress until DNS
changes.

1. [ ] github.com/nolastan/levees.org → Settings → Pages → **Custom domain**: change
       `learn.levees.org` to `levees.org` and Save. (`learn.levees.org` stops
       working now.)
2. [ ] In the DNS panel for levees.org:
       - replace the `@` A record `151.101.194.159` with the four A records above;
       - add the four AAAA records above;
       - change `www` from CNAME `levees.org.` to CNAME `nolastan.github.io.`;
       - delete the `learn` CNAME;
       - leave MX, TXT and `_dmarc` alone.
3. [ ] Back in Settings → Pages, wait for "DNS check successful". GitHub then gets a
       certificate for levees.org and www.levees.org; this usually takes minutes but
       can take up to an hour. Until it's issued, some visitors may see a
       certificate warning on https://levees.org.
4. [ ] When the **Enforce HTTPS** box becomes clickable, tick it.

## Right after

- [ ] https://levees.org/ shows the home page, from GitHub. The quickest tell:
      `curl -sI https://levees.org/ | grep -i server` says `GitHub.com`.
- [ ] `http://levees.org/` and `https://www.levees.org/` both end up at
      `https://levees.org/`.
- [ ] Spot-check a post, `/donate/`, `/feed/`, `/search/?s=levee`, a PDF under
      `/wp-content/uploads/` and `/?p=15704` (an old shortlink).
- [ ] Send a test email to an @levees.org address and reply from it.
- [ ] Google Search Console: the property stays verified (the TXT record stays).
      Submit `https://levees.org/sitemap.xml`, and remove the old AIOSEO sitemaps if
      they're listed (they now point to the new one anyway).
- [ ] Fathom: nothing to do; the new pages use the same site code (`TSAPDDRI`).
- [ ] Sandy's Claude environment: make sure its network access reaches `levees.org`
      (it reached `learn.levees.org` before).
- [ ] Ask Sandy's Claude to make one small change and confirm it shows up live.

## A few weeks later, if nothing came up

- [ ] Download a last backup from Flywheel, then cancel Flywheel.
- [ ] Cancel anything that only served WordPress (plugin licences, Akismet).
- [ ] Optionally raise the DNS TTLs back to an hour.

## If something goes badly wrong (rollback)

WordPress is still running on Flywheel, so going back is two changes:

1. DNS: put the `@` A record back to `151.101.194.159`, delete the AAAA records,
   and point `www` back to CNAME `levees.org.`.
2. Settings → Pages → Custom domain: back to `learn.levees.org` (re-add the `learn`
   CNAME to `nolastan.github.io.`).

Anything Sandy published after the switch exists only on the new site, so redo it in
WordPress if the rollback lasts.
