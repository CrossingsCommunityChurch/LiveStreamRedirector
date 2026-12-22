# LiveStreamRedirector

A tiny Azure Static Web App that redirects a livestream subdomain somewhere
else for a day, for example when one service is not meeting and everyone
should land on the same stream.

## What it does

Every request, on any path, gets a temporary (302) redirect to the URL in
`staticwebapp.config.json`. It is a 302 on purpose: browsers do not remember
it, so the subdomain works normally again as soon as the redirect is turned
off.

`index.html` is only a fallback in case the route rule is ever not applied.

## Changing the destination

Edit the `redirect` value in `staticwebapp.config.json` (and the matching URL
in `index.html`), then merge to `main`. The GitHub Action deploys it in about
a minute.

## Turning it on and off

The app only receives traffic for a subdomain while that subdomain's DNS
record points at it.

- **On:** point the subdomain's CNAME at this app's default hostname. The
  subdomain must first be added to the app as a custom domain (TXT validation
  lets you do that ahead of time) so it has a certificate.
- **Off:** point the CNAME back at the streaming platform.

Lower the record's TTL beforehand so the switch takes minutes, not an hour.
