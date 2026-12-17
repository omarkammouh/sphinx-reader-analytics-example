# The dashboard

The book author opens the dashboard at the Worker address followed by `/dashboard`. The browser asks for a user name and a password. The user name can be anything, and the password is the one the author chose during the set-up.

The dashboard shows:

- the number of visits, page views and engaged visits, and the total active reading time;
- a bar chart of visits per day;
- every page with its views, visits, entries and average active reading time;
- visits by country, by device and by the site readers came from.

The author can filter the figures by period (the last 7, 30 or 90 days, the last 12 months, or all time), by country and by device.

## How the figures are kept

The Worker stores every event in a Cloudflare D1 database. Every night at 00:20 UTC it adds up the previous day into daily totals. Today's figures are brought up to date when the author opens the dashboard, at most once every 15 minutes. Raw events are deleted after 90 days, and the daily totals are kept.
