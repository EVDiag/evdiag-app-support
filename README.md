# evdiag-app-support

The website of the EVDiag app: home page, support page with the message form, and
the privacy policy. Plain HTML, no build step. Made after `sent-decoder-support`.

| File | What it is |
|---|---|
| `index.html` | Home page |
| `support.html` | Common questions and the message form |
| `privacy.html` | Privacy policy (the app and this website) |
| `functions/api/contact.js` | Cloudflare Pages Function: sends the form to support@evdiag.net through Resend |
| `site.css`, `404.html`, `_headers` | Styles, not-found page, Cloudflare header rules |

## Hosting

Served by Cloudflare Pages at https://app.evdiag.net (project connected to this
repo, production branch `main`, no build command, output directory `.`, as
sent.evdiag.net is set up). It must be a **Pages** project, not a Worker.

The app and the stores link to https://app.evdiag.net/privacy and
https://app.evdiag.net/support: keep both addresses.

## Form settings (Cloudflare -> this Pages project -> Settings -> Variables and Secrets)

- `RESEND_API_KEY` - required, type Secret. Until it is set, the form answers
  "not configured" and the page shows the email address instead.
- `CONTACT_TO` - optional, default `support@evdiag.net` (comma-separated list allowed).
- `CONTACT_FROM` - optional, default `EVDiag <noreply@evdiag.net>`; must be on a
  domain verified in Resend.

A variable change takes effect on the next deployment (Deployments -> Retry deployment).
