# Mogenix Nutritionals Inc. — Corporate Website

Responsive multi-page B2B website for **Mogenix Nutritionals Inc.**, a planned Canadian natural health product and nutraceutical contract packaging partner based in Ottawa, Ontario.

## Architecture
- **Zero-build static site** (`index.html`) designed for instant deployment on **GitHub Pages**.
- **Hash-based client-side routing** (`#/`, `#/about`, `#/capabilities`, `#/capabilities/:slug`, `#/formats`, `#/quote`, `#/contact`, `#/privacy`, `#/terms`) — prevents 404 errors on static hosting.
- **Interactive Quote Builder** — capability and format CTAs automatically pre-select options on `#/quote` and update the live project summary.
- **Compliance-first copy** — adheres strictly to the Mogenix Website Developer Brief (no unverified facility, licensing, equipment, or MOQ claims).

---

## 1. Enable GitHub Pages (Temp Domain)
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment → Source**, choose **Deploy from a branch**.
3. Select **`main`** and **`/ (root)`**, then click **Save**.
4. Your site will be live within ~60 seconds at:
   `https://it-yogi-ns.github.io/mogenix-website/`

---

## 2. Activate Live Quote Form Delivery
`index.html` is pre-wired for both **Web3Forms** (recommended — free, unlimited forms, no backend) and **Formspree**.

### Option A: Web3Forms (Fastest — 30 seconds)
1. Go to [web3forms.com](https://web3forms.com/) and enter the destination email (e.g., `info@mogenixnutritional.ca` or a temporary inbox for testing).
2. Copy the **Access Key** emailed to you.
3. Open `index.html`, find `FORM_CONFIG` near the top of `<script>`, and paste your key into `web3formsAccessKey`:
   ```js
   const FORM_CONFIG = {
     web3formsAccessKey: "YOUR-ACCESS-KEY-HERE",
     formspreeEndpoint: ""
   };
   ```
4. Commit the change. Submissions will now arrive directly in your inbox with `Reply-To` set to the prospect's email.

### Option B: Formspree
1. Create a form at [formspree.io](https://formspree.io/) and copy the endpoint URL (e.g., `https://formspree.io/f/xxxxxxxx`).
2. Paste it into `formspreeEndpoint` inside `FORM_CONFIG` in `index.html` and commit.

*(While both values are blank, the form runs in demo mode so you can preview the full submission flow on your temporary URL.)*

---

## 3. Connect Your Custom Domain (`CNAME`)
> **Note:** Do **not** rename `CNAME.example` until your domain is registered and ready, or GitHub Pages will redirect away from the temp URL.

Once `mogenixnutritional.ca` (or `mogenixnutritionals.ca`) is confirmed:
1. Rename `CNAME.example` to `CNAME` (no extension) containing only the confirmed domain on a single line (e.g., `mogenixnutritional.ca`).
2. In your DNS provider, add these records:
   - **Apex (`@`) `A` records** (all 4):
     - `185.199.108.153`
     - `185.199.109.153`
     - `185.199.110.153`
     - `185.199.111.153`
   - **`www` `CNAME` record**:
     - `it-yogi-ns.github.io`
3. In **Settings → Pages**, confirm the custom domain is verified and check **Enforce HTTPS**.
