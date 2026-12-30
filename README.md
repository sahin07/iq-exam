# iq-exam

The website for iqexam.online: free IQ-style tests, brain games and guides.

It is a static site. Every page is a finished HTML file, so it needs no build step, no database and no server code.

## Put it online

- **Cloudflare Pages:** connect this repository, leave the build command empty and set the output folder to `/`.
- **GitHub Pages:** Settings, Pages, deploy from the `main` branch, folder `/ (root)`.

Then connect the domain iqexam.online in the host's settings.

The links start at `/`, so the site must run on its own domain, not in a subfolder such as `name.github.io/iq-exam`.
