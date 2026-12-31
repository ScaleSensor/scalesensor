# Integrations

Every connection, Sensor by Sensor: what you provide and what the Sensor can do with it. Each Sensor keeps its own connections, so you connect a source in each Sensor that needs it.

No Sensor ever asks for your App Store, Google or Meta password. You approve access on the platform's own page, or create a limited key you can revoke at any time. Saved keys are encrypted and never shown again.

## <img src="../assets/brand/revenue.svg" width="22" alt=""> Revenue Sensor

| Integration | What you provide | What it can do |
|---|---|---|
| App Store Connect | App Store Connect API key (Sales, Finance or Admin role) plus your Vendor Number | Read-only |
| Google Play | Sign in with a Play Console user who can view financial data, plus your reports' Cloud Storage address | Read-only |
| AdMob | Sign in with Google | Read-only |
| AppLovin MAX | Report Key | Read-only |
| Paddle | API key with read access | Read-only |
| Google Ads | Sign in with Google | Reads reports only |
| Meta Ads | Sign in with Meta | Read-only |
| TikTok Ads | Sign in with TikTok for Business | Read-only |
| Apple Search Ads | Key pair: you paste the public key into Apple Ads | Read-only |
| Unity Ads | Service account with the Advertise Stats API Viewer role | Read-only |

Setup steps: [Revenue Sensor docs](revenue-sensor.md)

## <img src="../assets/brand/refund.svg" width="22" alt=""> Refund Sensor

| Integration | What you provide | What it can do |
|---|---|---|
| App Store Connect | In-App Purchase key (Issuer ID, Key ID, .p8 file) | Answers Apple refund requests |
| App Store Server Notifications V2 | Your Refund Sensor URL in App Store Connect, or forwarded by RevenueCat, Adapty or Apphud | Receives only |
| Google Play | Temporarily unavailable | Paused |

Setup steps: [Refund Sensor docs](refund-sensor.md)

## <img src="../assets/brand/aireview.svg" width="22" alt=""> AI Review Sensor

| Integration | What you provide | What it can do |
|---|---|---|
| App Store Connect | App Store Connect API key with Admin or App Manager access | Posts replies you approve |
| Google Play | Sign in with a Google account that has Reply to reviews | Posts replies you approve |
| Google Business Profile | Sign in with Google as owner or manager of the location | Posts replies you approve |
| Instagram | Sign in with a Business or Creator account | Posts replies you approve |
| Facebook | Sign in with an account that manages the Page | Posts replies you approve |

Setup steps: [AI Review Sensor docs](ai-review-sensor.md)

## <img src="../assets/brand/roas.svg" width="22" alt=""> ROAS Sensor

Apps also need the ROAS Sensor SDK for ad attribution (websites use one script tag).

| Integration | What you provide | What it can do |
|---|---|---|
| Meta | Sign in with Meta, or a system user token | Reads spend. Sends conversions only if you turn it on |
| Google Ads | Sign in with Google, or a refresh token | Reads spend. Sends conversions only if you turn it on |
| TikTok | Sign in with TikTok for Business, or a long-term token | Reads spend. Sends conversions only if you turn it on |
| Apple Ads | Key pair (Read Only role is enough for reporting) | Reads spend. Keyword rules change bids only once you turn them live |
| AppLovin | Report Key | Reads spend. Postbacks only if you turn them on |
| Unity Ads | Service account with the Advertise Stats API Viewer role | Reads spend. Postbacks only if you turn them on |
| Mintegral | Access key and API key | Reads spend. Postbacks only if you turn them on |
| ChatGPT Ads | Advertiser API key | Reads spend. Sends conversions only if you turn it on |
| App Store Server Notifications | Signed notifications from Apple | Receives only |
| Google Play notifications | Notifications from Google Play | Receives only |
| RevenueCat | Signed webhook | Receives only |
| Stripe | Signed webhook | Receives only |
| Your own server | Server API | Receives only |

Setup steps: [ROAS Sensor docs](roas-sensor.md)

## <img src="../assets/brand/aso.svg" width="22" alt=""> ASO Sensor

ASO Sensor needs no connection to start. The optional ones unlock your own store data.

| Integration | What you provide | What it can do |
|---|---|---|
| App Store and Google Play public listings | Nothing: add any app by search or store link | Read-only |
| App Store Connect (optional) | App Store Connect API key | Reads store data. Sends listing text you approve to your draft version |
| Google Play Console (optional) | Google sign-in | Reads store data. Updates your listing only when you press publish |
| Apple Ads (optional) | Apple Ads connection | Read-only |

Setup steps: [ASO Sensor docs](aso-sensor.md)

## Which Sensors use each integration

| Integration | Revenue | Refund | AI Review | ROAS | ASO |
|---|:-:|:-:|:-:|:-:|:-:|
| App Store Connect | ✓ | ✓ | ✓ |  | optional |
| App Store Server Notifications |  | ✓ |  | ✓ |  |
| Google Play | ✓ | paused | ✓ | notifications | optional |
| Google Business Profile |  |  | ✓ |  |  |
| Instagram |  |  | ✓ |  |  |
| Facebook Pages |  |  | ✓ |  |  |
| Google Ads | ✓ |  |  | ✓ |  |
| Meta Ads | ✓ |  |  | ✓ |  |
| TikTok | ✓ |  |  | ✓ |  |
| Apple Ads (Search Ads) | ✓ |  |  | ✓ | optional |
| Unity Ads | ✓ |  |  | ✓ |  |
| AppLovin | MAX |  |  | ✓ |  |
| AdMob | ✓ |  |  |  |  |
| Paddle | ✓ |  |  |  |  |
| Mintegral |  |  |  | ✓ |  |
| ChatGPT Ads |  |  |  | ✓ |  |
| RevenueCat |  | forwarding |  | ✓ |  |
| Stripe |  |  |  | ✓ |  |

Optional means the Sensor works without it. Paused: Google Play support in Refund Sensor is temporarily unavailable. Forwarding: Refund Sensor can receive Apple's notifications through RevenueCat, Adapty or Apphud.

[← All docs](README.md)
