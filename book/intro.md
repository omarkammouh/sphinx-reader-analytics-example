# sphinx-reader-analytics example book

This book shows what the [sphinx-reader-analytics](https://github.com/omarkammouh/sphinx-reader-analytics) extension does in a real TeachBooks book. The extension counts how readers use an online book: which pages they open, how long they actively read each page, and where they come from. The figures go to the book author's own Cloudflare account and appear on a private dashboard.

This book counts its own readers with the extension. Every page you open here is counted anonymously, as the [Privacy](privacy.md) page explains.

## What this book shows

- [What is counted](what_is_counted.md) explains what the script on each page sends, and when.
- [Set up](set_up.md) gives the steps to add the extension to your own book.
- [Settings](settings.md) lists every setting of the extension.
- [The dashboard](dashboard.md) shows what the book author sees.
- [Privacy](privacy.md) gives a paragraph that you can copy into your own book.
- [Limits](limits.md) explains how many readers the free Cloudflare plan can count.

## How to add the extension to your book

Click the Deploy to Cloudflare button in the [README of the extension](https://github.com/omarkammouh/sphinx-reader-analytics#set-up-about-10-minutes-once). Then add one line to your book's `requirements.txt` and three settings to its `_config.yml`. The [Set up](set_up.md) page gives every step.
