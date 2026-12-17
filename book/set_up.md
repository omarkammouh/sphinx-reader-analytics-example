# Set up

Setting up the extension takes about 10 minutes, once. You need a free [Cloudflare account](https://dash.cloudflare.com/sign-up) and a free GitHub or GitLab.com account.

## 1. Create your analytics Worker

Click the button below. It opens Cloudflare's setup page for the analytics Worker.

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/omarkammouh/sphinx-reader-analytics)

Sign in to Cloudflare and to GitHub or GitLab when asked. Fill in two values on the setup page:

- `BOOK_URL`: the web address of your published book, for example `https://example.org/my-book/`.
- `DASHBOARD_PASSWORD`: a long password for your dashboard.

Click **Deploy**. Cloudflare copies the repository into your own GitHub or GitLab account, creates the Worker and its database, and shows the address of your Worker. Copy that address.

## 2. Add the extension to your book

Add this line to your book's `requirements.txt`:

```
sphinx-reader-analytics @ git+https://github.com/omarkammouh/sphinx-reader-analytics
```

Add these lines to your book's `_config.yml`, with your own Worker address and book address:

```yaml
sphinx:
  extra_extensions:
    - sphinx_reader_analytics
  config:
    reader_analytics_endpoint: https://book-analytics.your-name.workers.dev
    reader_analytics_book_urls:
      - https://example.org/my-book/
```

## 3. Publish your book again

Readers are counted from then on. Open your dashboard at your Worker address followed by `/dashboard`.
