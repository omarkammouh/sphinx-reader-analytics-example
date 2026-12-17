# Limits

The Worker runs on the free Cloudflare plan. That plan allows 100,000 requests and 100,000 written database rows per day, and 500 MB per database.

Each event writes one row when it arrives, and one more row when it is deleted after 90 days. A 20-minute reading visit sends about 40 events. Over time, the free plan carries roughly 1,200 such visits per day. These figures were measured in Cloudflare's local runtime.

When a limit is reached, new events are lost until midnight UTC. The book itself keeps working. For more readers, switch to the [Workers Paid plan](https://developers.cloudflare.com/workers/platform/pricing/), which costs at least 5 US dollars per month.

## Other limits

- Readers who block scripts, or use an ad blocker that blocks the Worker address, are not counted.
- A reader who opens the book in two tabs is counted as two visits.
- Your copy of the Worker does not update itself when the extension's repository changes. The [README](https://github.com/omarkammouh/sphinx-reader-analytics#updates) explains how to update it.
