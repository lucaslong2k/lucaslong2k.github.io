# Minh Hien — Profile Website

Personal profile website of **Minh Hien**, a self-taught, AI-native full-stack developer and independent software creator.

- Website: [lucaslong.id.vn](https://lucaslong.id.vn/)
- GitHub Pages: [lucaslong2k.github.io](https://lucaslong2k.github.io/)
- GitHub: [github.com/lucaslong2k](https://github.com/lucaslong2k)
- Email: [lucaslong2k@gmail.com](mailto:lucaslong2k@gmail.com)

## Stack

Plain HTML, CSS, and vanilla JavaScript. No build step, no framework, and no server-side code — deployable as-is on GitHub Pages or any static host / Nginx server.

## Structure

```text
index.html          Profile page (Vietnamese / English toggle)
404.html            Not-found page
assets/css/         Styles
assets/js/          Language toggle, reveal animations, copy-email
assets/img/         Avatar, favicons, social share image
site.webmanifest    Web app manifest
robots.txt
.nojekyll           Serve files as-is on GitHub Pages
```

## Featured projects

- [SWatch](https://github.com/lucaslong2k/SWatch) — lightweight self-hosted NVR/VMS for Linux
- [SPanel](https://github.com/lucaslong2k/spanel-rust) — single-binary Linux server control panel

> Straight talk: I am not a Rust specialist. Those Rust codebases were generated 100% by AI under my direction — my role is product definition, system constraints, real-world testing, and iteration.

## Custom domain

To serve this site at `lucaslong.id.vn` via GitHub Pages:

1. Add a `CNAME` file at the repository root containing only `lucaslong.id.vn`.
2. Point DNS to GitHub Pages (apex `A` records to GitHub Pages IPs, or `www` CNAME to `lucaslong2k.github.io`).
3. In repository **Settings → Pages**, set the custom domain and enable **Enforce HTTPS** once the certificate is issued.

Until DNS is switched, keep the `CNAME` file out of the repository so the site stays reachable at `lucaslong2k.github.io`.
