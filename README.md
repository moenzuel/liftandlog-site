# Lift & Log website

The public website for Lift & Log, a local-first fitness companion for iPhone, iPad, and Apple Watch.

## Pages

- `/` — product homepage
- `/privacy/` — app and website privacy policy
- `/support/` — troubleshooting and support contact
- `/terms/` — terms and fitness disclaimer

## Local preview

This site is plain static HTML and CSS with no build dependencies. From the repository root, run:

```sh
python3 -m http.server 8080
```

Then open <http://localhost:8080>.

Do not preview by opening the HTML files directly: root-relative links and assets are designed to be served from a web root.

## Publishing

GitHub Pages publishes the `main` branch from the repository root. `CNAME` declares the `liftandlog.com` custom domain, and `.nojekyll` keeps the source tree untouched during publishing.

Changes pushed to `main` are deployed automatically by GitHub Pages. Domain DNS is managed separately from this repository.

## Privacy and support content

App behavior is sourced from the Lift & Log application repository and should be reviewed whenever HealthKit access, network integrations, StoreKit products, storage, or deletion behavior changes. Public contact mail is `support@liftandlog.com`.
