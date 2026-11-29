# Rochses

Coming-soon site for Rochses, an independent fashion house. Styled with Tailwind CSS. Built by CG Design & Co. with [Astro](https://astro.build).

Live at **https://rochses.com** (hosted on Cloudflare Pages).

## Develop

```bash
npm install
npm run dev        # http://localhost:4321
npm run build      # static output in dist/
```

## Deploy (Cloudflare Pages)

Hosted on Cloudflare Pages, built from this repo's `main` branch. Every push to `main` goes live;
other branches get their own preview address.

1. Cloudflare dashboard → **Workers & Pages → Create → Pages → Connect to Git** → pick this repo.
2. Framework preset **Astro**, build command `npm run build`, output directory `dist`. Node comes
   from `.node-version`.
3. **Custom domains → Set up a domain**: add `rochses.com` and `www.rochses.com`. The domain is registered at
   Namecheap; its nameservers point at Cloudflare, which manages its DNS.

Security headers (HTTPS-only, no framing, nosniff, referrer policy, content security policy) live
in `public/_headers`. The fonts come from Google Fonts, which the policy allows. If you add an
outside service, add its address there too or the browser will block it.
`src/pages/404.astro` is the not-found page.

## Security

Two-step sign-in on GitHub, Cloudflare and Namecheap; registrar lock and auto-renew on the domain;
no DNS records left pointing at services that are no longer used (including the old GitHub Pages
site). Dependabot (`.github/dependabot.yml`) opens pull requests for security updates: check the
preview build, then merge.
