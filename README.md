# Pihopa LLC — Website

> **This private repository is the canonical copy** (2026-08-30). The original
> `hikinahayn/pwebsite` was created public by mistake; only its owner can change
> its visibility. Featured product: **OpsThreat AI** (Paradise Intelligence Group).

Static marketing site for **Pihopa LLC** (a SAM-registered Hawaii company) and its
technology brand **Paradise Intelligence Group**. Built to serve as the public
company website for Apple Developer Program organization verification.

## Contents

```
index.html      Home
about.html      About
services.html   Services
contact.html    Contact
styles.css      Shared stylesheet (all pages depend on this — keep it at the repo root)
```

No build step and no dependencies — plain HTML/CSS. Just serve the files as-is.

## Publish with GitHub Pages

1. Create a new GitHub repository and push these files to the **root** of the
   default branch (usually `main`). `index.html` must be at the repo root.
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Set **Branch** to `main` and folder to `/ (root)`, then **Save**.
5. Wait ~1–2 minutes. The live URL appears at the top of the Pages settings,
   e.g. `https://<username>.github.io/<repo>/`.

That public URL is what goes in the Apple Developer enrollment.

### Optional: custom domain (e.g. pihopallc.com)

A domain matching the legal entity name reads as most credible to Apple's
reviewers. To connect one:

1. In **Settings → Pages → Custom domain**, enter the domain and Save
   (this creates a `CNAME` file in the repo).
2. At your domain registrar, add the DNS records GitHub shows — typically an
   `A`/`ALIAS` record for the apex domain and/or a `CNAME` record for `www`
   pointing to `<username>.github.io`.
3. Enable **Enforce HTTPS** once the certificate is issued.

## Company details baked into the site

- Email: pihopallc@gmail.com
- Phone: 808-394-7017
- DUNS: 13-197-0194
- Location: Hawaii, USA

Update these in `contact.html` (and the footer of each page) if anything changes.

## Note on the contact form

The contact form uses a `mailto:` action, which opens the visitor's email client.
For a true server-side form, host on a platform with form handling (e.g. Netlify
Forms) or wire it to a form service — not required for Apple verification.
