# KAVION website — Cloudflare Worker (static assets)

Deploy:
    npx wrangler login
    npx wrangler deploy

After deploy the site is live at https://kavion-site.<your-subdomain>.workers.dev

Custom domain kavion.sa: add the zone to Cloudflare, copy ALL DNS records
(Zoho MX x3, SPF TXT, DKIM zmail._domainkey, zoho-verification TXT) BEFORE
changing nameservers at Sahabah, then uncomment "routes" in wrangler.jsonc and deploy again.
