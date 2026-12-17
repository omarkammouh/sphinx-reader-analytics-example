# sphinx-reader-analytics example book

This book shows what the [sphinx-reader-analytics](https://github.com/omarkammouh/sphinx-reader-analytics) extension does in a real TeachBooks book. The extension counts page views and active reading time, and sends them to the book author's own analytics Worker on Cloudflare. Click the chart icon at the top of each page and sign in with the demo password `demo-reader` to see this book's figures.

The book counts its own readers with the extension.

Read the book online: <https://omarkammouh.github.io/sphinx-reader-analytics-example/main/>

## Files in this repository

- `book/` holds the pages of the book, its `_config.yml` and its `_toc.yml`.
- `book/_config.yml` has the one setting of the extension, `reader_analytics_endpoint`, in the lines marked "sphinx-reader-analytics".
- `requirements.txt` lists the packages that the build installs. The extension is pinned to one commit.
- `analytics-worker/` holds the Cloudflare settings of this book's own analytics Worker, whose sign-in page shows the demo password. Authors of other books do not need it.
- `.github/workflows/call-deploy-book.yml` builds the book and publishes it on GitHub Pages after each push. It uses the [TeachBooks deploy-book workflow](https://github.com/TeachBooks/deploy-book-workflow).

## Build the book on your computer

You need Python 3.10 or newer.

```
pip install -r requirements.txt
teachbooks build book
```

Then open `book/_build/html/index.html` in your browser. Local copies are not counted, because the extension only counts pages under the published address (`html_baseurl`).

## License

The text of this book is licensed under [CC BY 4.0](LICENSE).
