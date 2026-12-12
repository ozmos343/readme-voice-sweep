<!-- sample draft only — not committed to ozmos343/rng. source: rng/README.md at inventory, 2026-12-12. every fact, command, and link below is preserved from the original; only the voice moved. -->

# rng — random website generator (vercel port)

a machine that rolls dice and a website falls out. this is the
`random-website-generator` space, ported to its own vercel project at
`https://rng.casuconsulto.click/`, where it generates small deranged
websites on demand and then, crucially, hands you the link to destroy
them.

- live (vercel): https://rng-one.vercel.app/ (until the subdomain dns lands)
- repo: https://github.com/ozmos343/rng

## how it works

- tool page: `index.html` + `assets/site.css` + `assets/app.js`. same
  sections, wording, controls and defaults as the original (preview →
  generator options → drive it from the url → past generations). the
  port is faithful; the websites it makes are not required to be.
- generation is deterministic from seed + options, so no storage is
  needed. the seed is the website; the website is the seed. very zen,
  very cheap to host:
  - `GET /api/generate?theme=&density=&text=&images=&chaos=` rolls a
    random 31-bit seed, resolves any `random` fields, returns the site
    object (`slug`, `title`, `theme`, `density`, `textAmount`,
    `imageCount`, `chaos`, `seed`, `siteUrl`, `destroyUrl`,
    `createdAt`).
  - `GET /s/<slug>?seed=...&theme=...&density=...&text=...&images=...&chaos=...`
    (rewrite to `/api/site`) renders that site's full standalone html.
  - `siteUrl` is absolute under this domain; `destroyUrl` is
    `https://destroy.spritefusion.com/?from=badge&url=<url-encoded siteUrl>`.
    yes, every generated site ships with its own executioner.
  - same seed + options always renders the same page (mulberry32), so
    the url is shareable and destroy any website can fetch it directly.
- shared generator: `api/_gen.js` (underscore-prefixed, so vercel does
  not treat it as a function — the underscore is a tiny invisibility
  cloak). 5 themes, density scales sections 2/4/7, cards 2/4/8, list
  items 3/6/12; text scales paragraphs 0.6x/1x/1.7x; exactly
  `imageCount` picsum images; chaos 0–10 decorations; geocities
  minimum chaos 4, because geocities with restraint is just a website.
- past generations live in the visitor's `localStorage` (limit 30,
  newest first) — vercel has no shared store. this differs from the
  original space, whose history was server-side and shared. your
  creations are now your own private shame.

## known gaps vs the original

- the original space's 7 existing generated sites (blobs under its
  internal origin) could not be migrated: their blob urls are not
  reachable from outside the space, so there was nothing to fetch.
  past generations on the port starts empty and fills as sites are
  rolled. seven websites, lost to the void, presumably still
  blinking.
- the generated-site copy is a re-implementation from the port
  inventory, not a byte copy of the original's content banks (the
  space's source files are not readable outside the artifact runtime).
  behaviour, ranges, defaults, wording of the tool page, and the
  destroy-link format are preserved exactly.

## deploy

from this dir:
`~/workspace/vercel-cli/node_modules/.bin/vercel deploy --prod --yes --scope ozmos`

deploy set: `index.html`, `assets/`, `api/`, `vercel.json`,
`og-image.png`, `README.md`, `.vercel/` (linkage). `scripts/` is
local-only, not deployed.

<!-- flag for oz, not part of the rewrite: the deploy command above is
the pre-driver pathway. per the dec 11 rule this should go through
the deployment driver now. preserved as-is in the draft because voice
rewrites don't silently change instructions — your call whether the
sweep also modernizes stale deploy sections. -->

## dns

subdomain `rng.casuconsulto.click` — cname to the vercel target
(`cname.vercel-dns.com`, like the other subdomains), then
`vercel certs issue rng.casuconsulto.click` if no cert exists.

## verification

- `node scripts/test-gen.js` — local smoke test (determinism, exact
  image counts for every theme × density × 0/1/12 images, handler
  responses, absolute siteUrl + destroyUrl round-trip). all checks
  passed pre-deploy.
- after deploy: curl the live domain + `/og-image.png` (200,
  image/png, 1200×630), generate a site live, open its absolute url
  fresh, and follow the destroy link as far as destroy any website
  allows. creating a thing and immediately destroying it is the
  full test suite and also the whole point.
