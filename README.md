# Practical Digital Studio

Free, standalone calculators for freelance businesses. Only the public marketing website is included; paid software is not in this repository.

## Cloudflare Pages
Create a new Git-integrated Pages project using this repository. Select branch `main`, framework preset None, root directory default, build command `exit 0`, and build output directory `public`. Enable automatic production deployments. No paid services, environment variables, secrets or backend required. Keep the existing deployment until the new URL has been tested.

## Local preview
From the repository root run `python -m http.server 8000 --directory public` and open http://localhost:8000.

## Release checklist
Check all calculator pages, validation, mobile layout, public Gumroad links, privacy page, and robots.txt. Do not commit customer ZIP files, credentials or personal data. Add canonical URLs and sitemap after the production URL is known.
