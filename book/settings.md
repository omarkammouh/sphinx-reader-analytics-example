# Settings

The extension has three settings. In Jupyter Book and TeachBooks they go under `sphinx:` and `config:` in `_config.yml`. In a plain Sphinx project they go in `conf.py`.

`reader_analytics_endpoint`
: The address of your analytics Worker, for example `https://book-analytics.your-name.workers.dev`. It must start with `https://`. While it is empty, the extension adds nothing to your pages.

`reader_analytics_book_urls`
: A list of the addresses of your published book. Pages are only counted under these addresses. Use the same addresses as `BOOK_URL` in the Worker. When the list is empty, every address except `localhost` is counted.

`reader_analytics_respect_do_not_track`
: `true` by default. The script sends nothing for readers whose browser has Do Not Track or Global Privacy Control switched on. Set it to `false` only if you have a good reason to count those readers.

## Settings of the Worker

The Worker has two settings of its own. You fill them in on Cloudflare's setup page.

`BOOK_URL`
: The addresses of your book, separated by commas. The Worker refuses events from pages outside these addresses.

`DASHBOARD_PASSWORD`
: The password of your dashboard.

To change them later, open the [Cloudflare dashboard](https://dash.cloudflare.com/), then go to **Workers & Pages**, your Worker, **Settings** and **Variables and Secrets**.

## This book's settings

This book uses these lines in its [`_config.yml`](https://github.com/omarkammouh/sphinx-reader-analytics-example/blob/main/book/_config.yml):

```yaml
    reader_analytics_endpoint: https://book-analytics-testing.o-kammouh.workers.dev
    reader_analytics_book_urls:
      - https://omarkammouh.github.io/sphinx-reader-analytics-example/
```
