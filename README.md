# nahshon

Landing page for לשכת נחשון מס' 88 (Nahshon Lodge No. 88), a Masonic lodge in
Bnei Brak operating under the Grand Lodge of Israel.

Plain static site — one `index.html` plus two logo images in `assets/`. No build
step, no dependencies, no secrets. Styling via the Tailwind CDN; fonts via Google
Fonts.

## Deploy (Cloudflare Pages)

Deployed as the `nahshon` Pages project and served at
**https://nahshon.makersprint.com/** (custom domain, DNS managed by Cloudflare).

Redeploy: `wrangler pages deploy . --project-name=nahshon --branch=main`.
