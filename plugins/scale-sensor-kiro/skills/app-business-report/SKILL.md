---
name: app-business-report
description: Write a short report on a mobile app business for a period, with reviews, refunds, revenue and ad results from Scale Sensor. Use when the user asks for a weekly or monthly summary, or how their apps are doing.
---

# App business report

## Step 1: Get the headline figures

Call `scalesensor_get_overview` with the period the user asked for. Leave it out for the last 28 days. Periods end yesterday at the latest.

Each product has a status. Report the ones marked `ok`. For the others, say in a few words why there are no figures.

If a product says it is still preparing its report, wait a minute and ask once more.

## Step 2: Look closer where it matters

Only when a figure moved clearly, or the user asked about it:

- Reviews: `aireview_get_insights`
- Refunds: `refund_get_overview`
- Revenue: `revenue_get_breakdown` with `dimension` set to `app` or `country`
- Ads: `roas_get_performance` with `dimension` set to `campaign`, and `roas_list_alerts`

Make at most five calls at the same time.

## Step 3: Write the report

1. The days it covers.
2. One line for each product: the main figure and the change from the period before.
3. Up to three things that need attention, with the figure behind each one.

Follow the notes that come with the figures. For example, the negative count for each app leaves out urgent reviews, so say that when you show it. Refund reasons cover all apps together, so do not link a reason to one app.

Name the product with each figure. Never add revenue from Revenue Sensor and ROAS Sensor together.

Give the figures. Do not give investment advice.
