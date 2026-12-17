---
title: Privacy Policy
---

# eBay Profit Sheets: Privacy Policy

_Last updated: December 17, 2026_

eBay Profit Sheets ("the add-on") is a Google Sheets add-on made by Eli Davis ("we", "us"). It copies your own eBay selling data into a Google Sheet you choose so you can see your profit. This policy explains what the add-on accesses and what happens to it.

## The short version

- Your eBay data goes **from eBay straight into your spreadsheet**. We do not run a server, and we never receive, see, store or sell your data.
- The add-on only works on **the spreadsheet it's opened in**. It cannot see your other files, your Google Drive, or your Gmail.
- The only outside services the add-on talks to are **eBay** (for your data) and, if you buy Pro, **Stripe** (only to check your license key).

## What the add-on accesses

### Google permissions

| Permission | Why |
|---|---|
| See, edit, create and delete only the specific Google Sheets spreadsheet the add-on is used in (`spreadsheets.currentonly`) | To write your orders, fees, payouts and profit into tabs in that spreadsheet, and to read back the cost-of-goods figures you type in. |
| Display and run third-party web content in prompts and sidebars inside Google applications (`script.container.ui`) | To show the add-on's sidebar and menu. |
| Connect to an external service (`script.external_request`) | To fetch your data from eBay's APIs, and to check a Pro license key with Stripe. The add-on's code only calls eBay's API addresses and `api.stripe.com`, and its manifest lists only those addresses as allowed. |
| Allow this application to run when you are not present (`script.scriptapp`) | Pro only, and only if you switch on auto-sync. It sets up a trigger that refreshes your data when you open that spreadsheet. |

### eBay data

With your permission (given on eBay's own sign-in page), the add-on reads, **read-only**:

- **Orders** (eBay Sell Fulfillment API): order and line-item IDs, dates, item titles, SKUs, quantities, prices, shipping charged, discounts, sales tax eBay collected, and order status.
- **Finances** (eBay Sell Finances API): fees, ad fees, shipping label costs, refunds, other charges, and payouts. For payouts this includes the payout account's nickname and **last four digits**, as eBay reports them.

The add-on **does not copy buyer names, usernames, addresses, emails or phone numbers** into your spreadsheet, even where eBay's data includes them.

## Where data is kept

- **In your spreadsheet:** the tabs the add-on creates. You control this spreadsheet and who it is shared with. Anyone you share it with can see this data.
- **eBay sign-in tokens:** stored in Google Apps Script's per-user storage ("User Properties"), which only your Google account can read through the add-on. They let the add-on fetch fresh data without asking you to sign in each time.
- **Sync bookkeeping** (time of last sync, and where an unfinished sync should continue): stored in the spreadsheet's own add-on storage ("Document Properties").
- Data is processed only inside Google's Apps Script environment while a sync runs. Nothing is sent to us or to any third party except your requests to eBay.

## What we don't do

- No analytics, tracking, advertising or profiling.
- No selling, renting or sharing of your data.
- No use of your data to train AI or machine-learning models.
- No one at eBay Profit Sheets can access your spreadsheet or tokens.

## Google API Services User Data Policy

eBay Profit Sheets' use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## Payments (Pro)

Pro is sold through **Stripe**. Stripe collects your payment details and email address under [Stripe's privacy policy](https://stripe.com/privacy); we never see your card details. After checkout you receive a license key (a Stripe checkout reference).

When you enter the key in the add-on, and about twice a day after that, the add-on sends **only that key** to Stripe (`api.stripe.com`) to check that your purchase is active. No eBay or spreadsheet data is ever sent to Stripe. The key and the last answer are stored in your per-user add-on storage ("User Properties"). As the seller, we can see your purchase records in our Stripe account, as with any Stripe purchase.

## Your choices and deleting data

- **Disconnect eBay:** click **Disconnect** in the add-on sidebar. This deletes the stored eBay tokens. You can also revoke access in your eBay account under Account → Permissions (third-party app access).
- **Remove the data:** delete the add-on's tabs or the spreadsheet.
- **Turn off auto-sync:** untick it in the sidebar, or uninstall the add-on.
- **Remove the add-on's Google access:** uninstall it (Extensions → Add-ons → Manage add-ons) and/or remove it at <https://myaccount.google.com/permissions>.

## Children

The add-on is meant for eBay sellers and is not directed at children under 13.

## Changes

If this policy changes, we will update the date above and, for material changes, note it in the add-on's listing.

## Contact

Eli Davis, [21elidavis@gmail.com](mailto:21elidavis@gmail.com).
