# Mogenix Nutritionals Inc. — Corporate Website

Responsive multi-page B2B website for **Mogenix Nutritionals Inc.**, a planned Canadian natural health product and nutraceutical contract packaging partner based in Ottawa, Ontario.

## Architecture
- **Zero-build static site** (`index.html`) designed for instant deployment on **GitHub Pages**.
- **Hash-based client-side routing** (`#/`, `#/about`, `#/capabilities`, `#/capabilities/:slug`, `#/formats`, `#/quote`, `#/contact`, `#/privacy`, `#/terms`) — prevents 404 errors on static hosting.
- **Interactive Quote Builder** — capability and format CTAs automatically pre-select options on `#/quote` and update the live project summary.
- **Compliance-first copy** — adheres strictly to the Mogenix Website Developer Brief (no unverified facility, licensing, equipment, or MOQ claims).

## Enable GitHub Pages (Temp Domain)
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment → Source**, choose **Deploy from a branch**.
3. Select **`main`** and **`/ (root)`**, then click **Save**.
4. Your site will be live within ~60 seconds at:
   `https://it-yogi-ns.github.io/mogenix-website/`

## Connecting a Custom Domain
Once `mogenixnutritional.ca` (or `mogenixnutritionals.ca`) is confirmed:
1. Go to **Settings → Pages → Custom domain** and enter the domain.
2. Point apex `A` records to GitHub Pages (`185.199.108.153` – `185.199.111.153`) and `www` `CNAME` to `it-yogi-ns.github.io`.
3. Enable **Enforce HTTPS**.

## Connecting Live Form Delivery
The `#/quote` form includes client-side validation and a spam honeypot. When the business email (`info@mogenixnutritional.ca`) is active, replace the simulated submission handler in `index.html` (`FORM_ENDPOINT`) with a Formspree, Web3Forms, or Cloudflare Worker endpoint.
