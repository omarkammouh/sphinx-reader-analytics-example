# The demo book's analytics Worker

This folder only holds the Cloudflare settings of the demo book's own analytics Worker, https://sphinx-reader-analytics-demo.o-kammouh.workers.dev. Its sign-in page shows the demo password (`DEMO_PASSWORD`), which opens the dashboard but not the settings, and it counts only this book (`BOOK_URL`). The code comes from the [sphinx-reader-analytics](https://github.com/omarkammouh/sphinx-reader-analytics) repository, which must be checked out next to this one.

Authors of other books do not need this folder: they use the Deploy to Cloudflare button.

To deploy a new version, run from this folder, with the extension repository next to this one:

```
npx wrangler deploy
```
