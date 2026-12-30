# Deployment

`aureka.photos` is not a website of its own yet: `aureka.photos` and
`www.aureka.photos` redirect to `https://aureka.at/products/photos`. The landing
page in `web/` is kept for later and is not deployed.

This guide is independent of the server. What is specific to the servers of
Aureka Systems is documented in their internal infrastructure repository.

## Redirect

Any web server can answer the redirect. With Caddy:

```caddyfile
aureka.photos, www.aureka.photos {
	redir https://aureka.at/products/photos temporary
}
```

The redirect is deliberately temporary (302), not permanent (301): browsers
cache a 301 indefinitely, so visitors would keep landing on `aureka.at` even
after the real site launches.

Point the A and AAAA records of both names to the server. A redirect over HTTPS
needs a certificate too; Caddy obtains it itself. Then check both names:

```bash
curl -I https://aureka.photos/
curl -I https://www.aureka.photos/
```

Expected: status 302 with `location: https://aureka.at/products/photos`.

## Launching the real site

The landing page is static, without a build step: a web server only has to serve
the directory `web/`. Replace the redirect with that server. For a container
behind a reverse proxy and deployment through GitHub releases, follow the
[deployment guide of aureka.at](https://github.com/aureka-systems/aureka.at/blob/main/docs/DEPLOYMENT.md).
