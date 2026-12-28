# 3CCS website

Company website for 3C Control Systems, LLC (AV control systems). Static pages: `index.html`, and `debugger.html` for the Signal Debugger user guide and changelog. Screenshots are in `assets/`. When a new debugger version is released, update the version and download link in `index.html` and the changelog in `debugger.html`.

## Hosting

Served by GitHub Pages from the `main` branch, root folder, at the custom domain in `CNAME` (3ccs.tech).

DNS for 3ccs.tech:
- `A` records for the bare domain: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
- `CNAME` record for `www`: `jtsmith8697.github.io`

Then under Settings > Pages, enter 3ccs.tech as the custom domain and tick "Enforce HTTPS" once the certificate is issued.

## Contact form

With `FORM_ENDPOINT` empty (near the bottom of `index.html`), the form opens the visitor's email app addressed to info@3CCS.tech with the details filled in. To receive submissions directly instead, create a form at a service such as Formspree and paste its endpoint URL into `FORM_ENDPOINT`.
