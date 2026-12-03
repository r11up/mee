# utsavpoudel.com.np

Personal site of **Utsav Poudel** — AI researcher in human-computer interaction, affective
computing and digital health. Static HTML, no build step, served by GitHub Pages at
[utsavpoudel.com.np](https://utsavpoudel.com.np).

## Structure

```
index.html          Landing — minimal type over an interactive graph-network canvas
about/index.html    About & research — headline, numbers, code, Fulcrum, awards, contact
assets/css/main.css Design system: white ground, black type, one motion vocabulary
assets/js/main.js   Nav, scroll reveals, counters, FAQ accordion
assets/js/hero.js   Landing canvas animation (no dependencies)
assets/m/           Icons and social images
sitemap.xml         Submitted to Google Search Console
robots.txt          Crawl policy
404.html            Not-found page
CNAME               Custom domain
```

## Editing

Everything is hand-written HTML — open the file and edit the text. There is no framework,
no package.json and nothing to install. To preview locally:

```bash
python3 -m http.server 8080
```

Then open <http://localhost:8080>.

## SEO notes

- Both pages carry JSON-LD: `Person`, `WebSite` and `ProfilePage` on `/`, plus
  `AboutPage` and `Person` on `/about/`. Schema only ever describes what is
  actually visible on the page — if you add a section back, add its markup back.
- The `sameAs` array is the important one — it ties this domain to Google Scholar,
  ResearchGate, LinkedIn, GitHub, Medium, Google Sites and Fulcrum. Keep it in sync
  whenever a profile is added or a handle changes.
- The four numbers on `/about/` (citations, papers, patents, Fulcrum students) are
  the only figures that go stale; the live list is linked out to Google Scholar.
- Update `sitemap.xml` `lastmod` when a page changes substantially.
- `index.html` carries a `google-site-verification` meta tag for the pouxuts@gmail.com
  Search Console property (URL prefix). Removing it unverifies that account.
- The `sameAs` list starts with ORCID (0000-0002-5800-1263), the strongest ID for a
  researcher. `alternateName` carries the spelling variants and the Devanagari name.
- `/about/` keeps the name in the `<h1>`; the big tagline above it is a `<p class="h1">`.
- Photo filenames start with `utsav-poudel-` and every alt text names him; the sitemap
  lists them as `<image:image>` so Google Images ties them to the name.
- Icons: `/favicon.ico` (32+48), `icon-96`, `icon-180` (Apple), `icon-192`. Don't point
  the 31px nav mark back at `7.png`, which is 125 KB.
- `/llms.txt` is a plain-text profile for AI search tools (ChatGPT, Perplexity, Claude).
  Keep it in step with the pages.
- IndexNow: the key file is `/3a41930c638f5c040dad900697de1219.txt`. After a push, ping Bing and Yandex with
  `curl -s -X POST https://api.indexnow.org/indexnow -H 'Content-Type: application/json' -d '{"host":"utsavpoudel.com.np","key":"3a41930c638f5c040dad900697de1219","urlList":["https://utsavpoudel.com.np/","https://utsavpoudel.com.np/about/"]}'`

## Cloudflare caching — important when deploying

The domain sits behind Cloudflare, which caches `/assets/**` for four hours
(`cf-cache-status: HIT`). After changing CSS or JS, **bump the `?v=` number on the
`main.css`, `main.js` and `hero.js` links** in `index.html`, `about/index.html` and
`404.html` — a new URL is a cache miss, so visitors get the new file immediately.
Otherwise your change is live on GitHub but invisible on the site for hours.
HTML itself is not cached this way and updates within about a minute of a push.
