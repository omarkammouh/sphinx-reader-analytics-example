# Set up

You need a free [Cloudflare account](https://dash.cloudflare.com/sign-up) and a free [GitHub account](https://github.com/signup). Create them first if you do not have them yet. Then follow the four steps below. The red boxes in the pictures show what to click.

## Step 1: Create your analytics

Click this button. It opens Cloudflare.

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/omarkammouh/sphinx-reader-analytics)

Click **New GitHub connection** and allow it. You do this only the first time. Then click **Deploy**. Leave all other fields as they are.

```{image} figures/step1-cloudflare-deploy.png
:alt: Cloudflare's setup page, with New GitHub connection and Deploy marked
:width: 480px
```

Wait one or two minutes until Cloudflare says it is finished. It then shows the address of your analytics, which ends in `workers.dev`. Click that address.

## Step 2: Choose a password

Your analytics page opens. Type a password twice and click **Finish setup**. Keep the password in your password manager.

```{image} figures/step2-choose-password.png
:alt: The setup page with the two password fields and Finish setup marked
:width: 480px
```

## Step 3: Copy two pieces of text into your book

The next page shows two pieces of text, with your own address already filled in. Click **Copy** and paste each one into the file it names: `_config.yml` and `requirements.txt`. Then publish your book as you always do.

```{image} figures/step3-copy-lines.png
:alt: The page with the text to copy and the Copy buttons marked
:width: 480px
```

## Step 4: Open your statistics

Open your published book. Click **Analytics** at the top of any page and sign in with your password. Your first visit connects the statistics to your book, and from then on every reader is counted.

```{image} figures/step4-dashboard.png
:alt: The dashboard with visits, page views and reading time
:width: 480px
```

Under **Settings** in the dashboard you can check that your book's address is shown. You can also change your password there.
