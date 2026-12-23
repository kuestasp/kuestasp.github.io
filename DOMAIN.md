# trytalent.ai → this site

Status 2026-12-23: **trytalent.ai is still unregistered** (RDAP 404, DNS NXDOMAIN).
Nothing can sit on the name until someone buys it.

Site files: `index.html` (single file, no deps). Live copy right now:
https://8080-agrkjklo3dtdgtc5nnnlj6wvki.instabox.tech

## Buy the name

.ai is ~$70–100/yr. Any registrar: Porkbun, Namecheap, Cloudflare Registrar, Dynadot.

## Point it at the site — pick one

### A. Cloudflare Tunnel (free, no server IP needed)
Run the site locally (or in a box) on :8080, then:

    cloudflared tunnel login
    cloudflared tunnel create trytalent
    cloudflared tunnel route dns trytalent trytalent.ai
    cloudflared tunnel run --url http://127.0.0.1:8080 trytalent

Cloudflare terminates TLS for trytalent.ai and forwards to the tunnel.

### B. A host with a public IP
Copy `index.html` to `/var/www/trytalent`, serve on :80 (nginx/caddy), then:

    A     trytalent.ai      → <vps ip>
    CNAME www.trytalent.ai  → trytalent.ai

### C. Static host (Cloudflare Pages / Netlify / Vercel)
Drag the `trytalent.ai/` folder in, add `trytalent.ai` as the custom domain — the host
gives you a TLS cert automatically.

Note: the instabox `*.instabox.tech` URL only answers on its own hostname
(Host: trytalent.ai → 404), so a bare CNAME to it will not work — use A/B/C above.
