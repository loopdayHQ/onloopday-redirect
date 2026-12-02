# onloopday.com redirect

Serves onloopday.com after the website moved to loopdayapp.com (repo `loopdayHQ/website`).

- Every old URL forwards to the same path on loopdayapp.com (`privacy-policy/`, `terms-of-service/`, `refund-policy/`, `support/` and `index.html` explicitly; anything else through `404.html`). Shipped app builds link to www.onloopday.com/privacy-policy and /terms-of-service from the paywall, so these must keep working.
- `.well-known/apple-app-site-association` and `assetlinks.json` are served directly (not redirected): the iOS app claims `applinks:onloopday.com`, and Apple does not follow redirects for this file.
- Email (MX), verification TXT records and the api-*/ai-*/auth subdomains of onloopday.com are separate DNS records and unaffected.

## Cutover (not done yet)
1. Add a `CNAME` file containing `onloopday.com` and push.
2. At GoDaddy, point `onloopday.com` A records to 185.199.108.153, .109.153, .110.153, .111.153 and `www` CNAME to `loopdayhq.github.io`, replacing the Framer records only.
3. Wait for GitHub's certificate, then tick Enforce HTTPS.
