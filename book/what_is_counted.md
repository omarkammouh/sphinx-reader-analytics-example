# What is counted

The extension adds a small script to every page of the book. The script sends two kinds of events to the author's analytics Worker.

Page view
: Sent once when a reader opens a page. It holds the page address, the page title and the site the reader came from, for example a search engine or a course page.

Reading time
: Sent every 30 seconds while the reader is active on the page, and once more when the reader leaves the page. A reader is active when the page is visible and they have scrolled, clicked, touched or typed in the last minute. A page that is open in a background tab does not count as reading.

The Worker adds two things that the script does not send. It derives the reader's country from their connection, and the device type (computer, tablet or phone) from their browser. It does not store the IP address.

## Visits

The script keeps a random visit number in the browser's session storage. All pages that a reader opens within one visit carry the same number. A visit ends when the reader closes the tab, or after 30 minutes without activity. The number cannot be linked to a person, and it is gone when the tab closes.

A visit is counted as engaged when the reader opens at least two pages, or reads one page actively for at least 10 seconds.

## What is not counted

- Local previews of the book on the author's computer, because the extension only counts pages under the addresses in `reader_analytics_book_urls`.
- Readers whose browser sends Do Not Track or Global Privacy Control.
- Search engines and other bots.
- Anything the reader types or answers in the book. The script never reads the page content or the browser's local storage.
