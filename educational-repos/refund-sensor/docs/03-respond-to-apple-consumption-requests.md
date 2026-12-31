# How to respond to Apple consumption requests correctly

**By the end you will have a process that answers Apple's `CONSUMPTION_REQUEST` within 12 hours, with your customer's consent, and a log of what you sent and how Apple decided.**

**Time:** 20 min · **Level:** Intermediate · **You need:** App Store Server Notifications V2 working (guide 02), App Store Server API keys, your purchase and usage records · **Last reviewed:** December 2026

## What you will learn

- What a consumption request is, and what it is not
- When Apple allows a reply
- What each field means and how to fill it
- How to log what you sent and match it to Apple's final decision

## The flow

```mermaid
flowchart LR
    A["CONSUMPTION_REQUEST<br/>arrives"] --> B["Verify and<br/>save it"]
    B --> C{"Customer<br/>agreed?"}
    C -->|No| D["Do not reply"]
    C -->|Yes| E["Fill in<br/>the fields"]
    E --> F["Send within<br/>12 hours"]
    F --> G["Log what you sent<br/>and the status"]
    G --> H["REFUND or<br/>REFUND_DECLINED"]
    D --> H
    H --> I["Record the outcome"]
```

## Step 1: Understand what the request is

When a customer asks Apple for a refund on an In-App Purchase, Apple can send your server a `CONSUMPTION_REQUEST` notification. Apple is asking whether you have information that helps it make a fair decision.

Four facts to keep in mind:

- **Apple decides.** Apple says it uses a variety of factors. Your data is one of them. The final outcome can differ from what you send.
- **Responding is optional.** Apple can approve or decline with or without your data.
- **You have 12 hours.** Apple's documentation says to respond within 12 hours of receiving the notification.
- **It covers all product types** on the current endpoint: consumable, non-consumable, non-renewing subscription and auto-renewable subscription. It does not support a subscription bundle or suite.

> [!NOTE]
> Apple's older Send Consumption Information V1 endpoint, with a longer field list, is now for purchases that use the Advanced Commerce API. Other In-App Purchases use the current Send Consumption Information endpoint, described below.

**Done when:** your team knows what the request is, and that the final decision is Apple's.

## Step 2: Check that you have the customer's consent

The request body has a `customerConsented` field. Apple allows a reply only if the customer agreed to share their data. If they did not agree, do not reply.

Getting that consent is the developer's responsibility, and the requirements depend on where you sell. Apple explains them on its [customerConsented](https://developer.apple.com/documentation/appstoreserverapi/customerconsented) page.

**Done when:** you have your customers' consent to share this data.

## Step 3: Fill in each field

The current endpoint is `PUT https://api.storekit.apple.com/inApps/v2/transactions/consumption/{transactionId}` (sandbox: `api.storekit-sandbox.apple.com`). The `transactionId` comes from the notification. Authenticate with the same signed JWT you use for other App Store Server API calls.

The request body (`ConsumptionRequest`) has five fields:

| Field | What it means | Where the value should come from |
|---|---|---|
| `customerConsented` | The customer consented to share this data | `true` when the customer agreed |
| `deliveryStatus` | Whether you delivered a working purchase: `DELIVERED`, `UNDELIVERED_QUALITY_ISSUE`, `UNDELIVERED_WRONG_ITEM`, `UNDELIVERED_SERVER_OUTAGE`, `UNDELIVERED_OTHER` | Your fulfilment logs |
| `consumptionPercentage` | How much was consumed, in milliunits (100% = `100000`) | Your usage records. Leave it out for auto-renewable subscriptions (Apple calculates it from elapsed time). Must be `0` if not delivered |
| `sampleContentProvided` | You offered a free sample, a trial, or information about how the content works before purchase | Your product setup (trial offered, preview shown) |
| `refundPreference` | Optional: `DECLINE`, `GRANT_FULL` or `GRANT_PRORATED` | Your choice (step 4) |

Rules from Apple's docs that cause errors if ignored:

- If `deliveryStatus` is not `DELIVERED`, `consumptionPercentage` must be `0`.
- Do not include `consumptionPercentage` for an auto-renewable subscription.
- If you choose `GRANT_PRORATED` for a consumable, non-consumable or non-renewing subscription, the percentage must be greater than `0` and less than `100000`.

**Done when:** every field is filled in. Send accurate information about the purchase.

## Step 4: Choose a refund preference

`refundPreference` is optional. It tells Apple the outcome you would prefer. Apple makes the final decision.

| Value | What it tells Apple |
|---|---|
| `DECLINE` | You prefer that the refund is declined |
| `GRANT_FULL` | You prefer a full refund |
| `GRANT_PRORATED` | You prefer a partial refund, based on how much was used |
| Left out | You have no preference |

**Done when:** you know which preference you send, if any.

## Step 5: Send on time and record what you sent

Respond within 12 hours. Process requests as they arrive rather than in a nightly batch. Then log every request in a consumption request table, linked to your [refund log](../templates/refund-log-template.csv) by transaction ID:

| Column | Example |
|---|---|
| `transaction_id` | `2000000000000001` |
| `received_at_utc` | 2026-11-10 08:14 |
| `responded` | yes / no |
| `sent_at_utc` | 2026-11-10 08:15 |
| `fields_sent` | `DELIVERED`, 30000, true, `GRANT_PRORATED` |
| `http_status` | 202 |
| `outcome` | refund / declined / pending |

**Done when:** every request in the last week has a row, including the ones you did not answer.

## Step 6: Match the outcome

Apple's final answer arrives as `REFUND` or `REFUND_DECLINED` for the same transaction. Update the row's `outcome`. Later, a `REFUND_REVERSED` may arrive: record it, restore access (guide 02).

Review outcomes monthly. A pattern of refunds marked `UNDELIVERED_SERVER_OUTAGE` is a reliability problem to fix, not a refund problem.

**Done when:** no row stays `pending` for more than a few days without a reason.

## Worked example

Example Studio sells a $4.99 "500 Gems" consumable. Two requests arrive on one day, and both customers agreed to share their data:

| Request | What happened | What is sent |
|---|---|---|
| A | 500 Gems delivered, 150 spent | `DELIVERED`, `consumptionPercentage` 150 ÷ 500 = 30% = `30000`, `sampleContentProvided` false, `GRANT_PRORATED` |
| B | Gems never credited (server error) | `UNDELIVERED_SERVER_OUTAGE`, `consumptionPercentage` `0`, `sampleContentProvided` false, `GRANT_FULL` |

Check A: 150 ÷ 500 = 0.30, and 0.30 × 100000 = 30000 milliunits.

Apple makes the final decision on both.

## Try it yourself

A customer bought 1,200 coins and spent 846 of them. Delivery worked, and the customer agreed to share their data. What `consumptionPercentage` and `deliveryStatus` do you send?

<details>
<summary><strong>Show the answer</strong></summary>

846 ÷ 1,200 = 0.705, and 0.705 × 100000 = `70500` milliunits, with `deliveryStatus` `DELIVERED`.

</details>

## Common mistakes

- **Guessing consumption.** Fix: use your usage logs.
- **Sending a percentage for subscriptions.** Fix: omit `consumptionPercentage` for auto-renewable subscriptions.
- **Answering after 12 hours.** Fix: process on arrival, and alert when a request is more than a few hours old.
- **Never checking outcomes.** Fix: match every request to `REFUND` or `REFUND_DECLINED`.

## Checklist

- [ ] The customer agreed to share their data
- [ ] The information sent is accurate
- [ ] You know which refund preference you send, if any
- [ ] Requests are answered within 12 hours
- [ ] Every request and its outcome is logged

## Official sources

- Apple: [Send Consumption Information](https://developer.apple.com/documentation/appstoreserverapi/send-consumption-information)
- Apple: [ConsumptionRequest](https://developer.apple.com/documentation/appstoreserverapi/consumptionrequest)
- Apple: [customerConsented](https://developer.apple.com/documentation/appstoreserverapi/customerconsented)
- Apple: [Send Consumption Information V1](https://developer.apple.com/documentation/appstoreserverapi/send-consumption-information-v1)
- Apple: [notificationType](https://developer.apple.com/documentation/appstoreservernotifications/notificationtype)
- Apple: [Support customers and handle refunds (WWDC21)](https://developer.apple.com/videos/play/wwdc2021/10175/)

---

[← Previous: How to monitor mobile app refunds](02-monitor-mobile-app-refunds.md) · [All tutorials](README.md) · [Next: Google Play refunds, voided purchases and chargeback reviews →](04-google-play-refunds-and-chargebacks.md)

<sub>Want this done automatically? Refund Sensor handles the Apple side for you: it answers Apple refund requests inside Apple's response window (about 12 hours) and tracks every outcome against the original order. [Start free](https://refundsensor.com/?utm_source=github&utm_medium=docs&utm_campaign=refund-sensor-tutorials), no credit card required.</sub>
