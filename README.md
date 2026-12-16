# Channel Flow Tag for Google Tag Manager Web Container

The **Channel Flow** web tag records where each visitor comes from. It stores the source/medium of the first visit, the last one, and every one in between in first-party cookies, set from the browser.

It writes the same cookies, with the same names, values and encoding, as the [Channel Flow tag for the server container](https://github.com/stape-io/channel-flow-tag). A site that moves to server-side tagging later keeps its visitors' history.

> **Run only one Channel Flow tag per site, web or server.**
> When a server container is available, prefer the [server tag](https://github.com/stape-io/channel-flow-tag).

## Cookies

### Journey

| Cookie | Value |
|---|---|
| `channel_flow` | Every source/medium of the visitor, in order, e.g. `google/organic,facebook/cpc` |
| `channel_flow_first` | The first source/medium |
| `channel_flow_last` | The last source/medium |

### UTM parameters (optional)

| Cookie | Value |
|---|---|
| `utm_source_first`, `utm_medium_first`, `utm_campaign_first`, `utm_content_first`, `utm_term_first` | The first UTM parameters the visitor arrived with |
| `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term` | The last UTM parameters the visitor arrived with |

### Touch details (optional)

`cf_first_*`, `cf_last_*` and `cf_<click ID>` cookies. See [First and last touch details](#first-and-last-touch-details).

## Settings

### Cookie encoding

Cookie values are URI-encoded by default: `google/organic,facebook/cpc` is stored as `google%2Forganic%2Cfacebook%2Fcpc`. Decode them (e.g. with `decodeURIComponent`) when reading them outside of this tag.

To store raw values instead, enable **Do not encode cookie values**. Previous versions of the tag stored cookies unencoded, so enable this option to keep that behavior.

### Cookie size limit

The `channel_flow` cookie grows with every new source/medium. Browsers drop cookies larger than 4096 bytes, and some web servers (e.g. nginx) reject requests with a large Cookie header with `400 Bad Request`.

With **Limit cookie size** enabled (the default for new tags), each cookie stays within the **Maximum cookie size**: 4096 bytes by default, configurable between 100 and 4096.

- When `channel_flow` would exceed the limit, the oldest channels are removed to make room for the newest one.
- The first channel is always kept, so `channel_flow_first` never changes.
- A cookie that still exceeds the limit (e.g. because of a very long UTM value) is not set.

Tags created before this option existed keep the previous behavior (no limit) until it is enabled.

### Cookie domain and SameSite

| Setting | Default | Notes |
|---|---|---|
| Cookie domain | `auto` | The browser sets the cookies on the highest domain it allows, e.g. `example.com` for `www.example.com`, the same domain the server tag uses |
| SameSite | `Lax` | |

Cookies are always `Secure`, so the tag stores nothing on plain `http://` pages.

### Own domains

By default, only the page's own hostname counts as an internal referrer. If visitors move between subdomains (e.g. `www.example.com` and `app.example.com`), add `example.com` to **Own Domains**. A referrer on that domain or any of its subdomains then counts as an internal visit, not a referral.

### URL and referrer

By default, the tag reads the page URL and `document.referrer`. You can provide variables instead.

In single-page apps, the browser keeps reporting the original referrer after route changes, so the tag only uses the referrer on its first run in a page load.

### Consent

- **Only execute in case consent given**: the tag sets cookies only when all selected consent types ([Google Consent Mode](https://support.google.com/tagmanager/answer/10718549)) are granted.
- **Wait for consent on this page** (on by default): a tag that fires before consent waits for it on the same page, then sets the cookies with the URL and referrer from when it fired. If the visitor leaves the page before consenting, nothing is stored for that visit.

## Paid click IDs in the journey

Google Ads auto-tagging adds a `gclid` but no UTM parameters, so the referrer would record the click as `google/organic`.

With **Use click IDs to detect paid traffic** enabled (the default), a visit without `utm_source` or `utm_medium` that carries a click ID used only on ad clicks is recorded as that platform's paid traffic:

| Click ID | Recorded as |
|---|---|
| `gclid`, `gbraid`, `wbraid` | `google/cpc` |
| `dclid` | `google/display` |
| `msclkid` | `bing/cpc` |
| `ttclid` | `tiktok/cpc` |
| `li_fat_id` | `linkedin/cpc` |
| `twclid` | `twitter/cpc` |
| `ScCid` | `snapchat/cpc` |
| `rdt_cid` | `reddit/cpc` |

`fbclid` and `epik` never count, because they also appear on organic links.

Tags created before this option existed keep their previous journey until they are opened and saved.

## First and last touch details

Enable **Store first and last touch details** to keep the first and the last marketing touch, and the latest value of each click ID. CRMs and offline conversion uploads can then read them when a lead or purchase happens. The journey and UTM cookies don't change.

A **marketing touch** is a visit with UTM parameters, a click ID or an external referrer. Direct visits, referrers on own domains, and referrers matched by the exclude or ignore expressions don't count.

> **Trigger: once per page.**
> Fire Channel Flow once per page load, with a Page View or Initialization trigger (plus a History Change trigger in single-page apps), not on every event. With touch details on, each run re-sends the stored touch cookies to keep them alive: about 10 to 25 cookies. On every event, that cost repeats for each click, scroll or form interaction.

### Touch cookies

| Cookie | Value |
|---|---|
| `cf_first_source`, `cf_last_source` | `utm_source`; otherwise inferred from the click ID (`google` for `gclid`); otherwise the referrer (search engine name, or the referrer hostname) |
| `cf_first_medium`, `cf_last_medium` | `utm_medium`; otherwise inferred from the click ID (`cpc` for `gclid`); otherwise `organic` or `referral` |
| `cf_first_campaign`, `cf_first_term`, `cf_first_content`, `cf_first_id` (and `cf_last_*`) | `utm_campaign`, `utm_term`, `utm_content`, `utm_id` |
| `cf_first_<click ID>`, `cf_last_<click ID>` | Click IDs in the touch's URL, e.g. `cf_last_gclid` |
| `cf_first_landing_page`, `cf_last_landing_page` | Landing page URL, without the query string unless **Keep landing page query string** is enabled |
| `cf_first_referrer`, `cf_last_referrer` | External referrer URL, without the query string |
| `cf_first_ts`, `cf_last_ts` | Time the touch started, in milliseconds since 1970 |
| `cf_<click ID>` | Latest value of each click ID, e.g. `cf_gclid`, `cf_ttclid` |

### How the touches are written

**First touch**
- Written once, on the first marketing touch, and never changed afterwards.
- With **First touch includes direct visits** enabled, it is the very first visit instead. A visit without a marketing signal is stored as `(direct)` / `(none)` with its landing page, like `channel_flow_first`.
- On a tag that already ran without this option, the first touch starts from the next marketing touch. It can then differ from `channel_flow_first` for visitors who arrived before.

**Last touch**
- Each new marketing touch replaces it. It never includes direct visits.
- A visit with the same source, medium, campaign and click IDs as the stored last touch only counts as new after the **Repeat touch window** (30 minutes by default). Reloads and later events on the landing page don't move it.
- A new last touch deletes the last-touch cookies it doesn't have, so a `gclid` from an older visit never stays next to a new Facebook touch.

**Lifetime**
- The touch cookies use the **Cookie lifetime** setting and are extended on every hit, like the other Channel Flow cookies.
- `cf_*_ts` keeps the time the touch started, so a CRM or upload job can apply its own attribution window.

### Click IDs

Each platform's offline conversion upload needs its own click ID, and a visitor can click ads from several platforms before converting. The `cf_<click ID>` cookies keep the latest value for every platform, whatever came in between.

These cookies are written only when a new value arrives and are not extended on later visits. Each one expires a fixed number of days after the click, so an existing cookie means the click is still inside the platform's longest window.

Defaults, editable in the **Click IDs** table (where you can also add your own parameters):

| Click ID | Lifetime | Basis |
|---|---|---|
| `gclid`, `gbraid`, `wbraid` | 90 days | Google Ads click-through conversion window, 90 days at most |
| `dclid` | 90 days | Campaign Manager 360 Floodlight click lookback, 90 days at most |
| `fbclid` | 90 days | Meta's recommended `_fbc` cookie lifetime |
| `ttclid` | 28 days | TikTok click-through window, 28 days at most |
| `msclkid` | 90 days | Microsoft Advertising conversion window, 90 days at most |
| `li_fat_id` | 365 days | LinkedIn post-click window, up to 365 days for purchase and lead conversions |
| `twclid` | 395 days | No official window found; long default so no ID is dropped early |
| `ScCid` | 28 days | Snapchat click attribution, 28 days at most |
| `epik` | 60 days | Pinterest click window, 60 days at most |
| `rdt_cid` | 395 days | No official window found; long default so no ID is dropped early |

When a visit has click IDs but no `utm_source`/`utm_medium`, the first known click ID in the table sets the source and medium: `google` / `cpc` for `gclid`, `bing` / `cpc` for `msclkid`, `tiktok` / `cpc` for `ttclid`, and so on.

`fbclid` and `epik` never do: Facebook adds `fbclid` to organic link clicks, and `epik` has been seen on organic Pinterest pins. The referrer decides instead. A shared link that still carries a click ID counts as paid again.

### What this data is for

**Use it for operational work:** putting the source, channel and click IDs on the CRM record when a lead is created, offline conversion uploads, lead routing, and sending a channel value to ad platform and CRM tags.

**Don't use it as the source of truth for reporting.** GA4 and the ad platforms use their own models (sessions, lookback windows, cross-device, view-through). Their numbers will differ from these cookies, which only record what this website saw under the rules above.

### Limits

- A server Channel Flow tag with the HttpOnly flag enabled sets cookies this tag can't read.
- Tags that run before this tag on a page don't see the cookies it sets. Fire Channel Flow early, e.g. on the Initialization trigger.

## Recipes

The recipes that use Stape Store or Firestore need a server container, which receives the cookies this tag sets with each request.

### Turn the touches into a channel

The Channel Grouping variable ([web](https://github.com/stape-io/channel-grouping-web-variable) or [server](https://github.com/stape-io/channel-grouping-variable)) reads the `cf_first_*` or `cf_last_*` cookies and returns a clean channel name, such as Paid Search, Paid Social or Email, using GA4's default channel rules.

### Restore touches across devices and domains

Use two [Cookie reStore](https://github.com/stape-io/cookie-restore-tag) tags, keyed by user ID or a hashed email:

1. **First touch:** one tag for the `cf_first_*` cookies, with **Overwrite existing cookies with the restored values** enabled. The stored first touch wins and is restored onto a new device.
2. **Everything else:** one tag for the last-touch, click ID and journey cookies (`cf_last_*`, `cf_<click ID>`, `channel_flow*`), with that option disabled. The current value wins.

### Attribution for conversions that arrive without cookies

A CRM webhook (e.g. "deal won") sent to the server container has no browser cookies. Store the click IDs while the visitor is on the site, then look them up by email at conversion:

1. **On the website's events**, a [Stape Store reStore variable](https://github.com/stape-io/stape-store-restore-variable) keyed by email or user ID stores the `cf_<click ID>` cookies and the touch cookies you need. Use `cf_<click ID>`, not `cf_last_*`, so each platform keeps its own latest ID.
2. **On the webhook event**, a reStore variable in **Only restore data** mode, keyed by the same email, returns the stored click IDs for the offline conversion tags.

reStore replaces a stored value with any current non-empty value. To keep the first touch, feed first-touch fields through a second reStore variable in **Only restore data** mode: use the stored value when there is one, otherwise the cookie.

The same works with the [Firestore reStore variable](https://github.com/stape-io/firestore-restore-variable).

Keep in mind:
- The lookup key is personal data, so store it hashed where you can.
- Write to the store only after consent.
- Each lookup is one extra request per event.
- Journeys from two devices are not merged.

### Send the values to a CRM

- **Web GTM:** read the cookies with 1st Party Cookie variables and put them into the form's hidden fields. Enable **URI-decode cookie**, since values are URI-encoded by default.
- **Server GTM:** read the cookies with Cookie Value variables and map them to the custom fields of the [HubSpot](https://github.com/stape-io/hubspot-tag), [GoHighLevel](https://github.com/stape-io/gohighlevel-tag) or [Pipedrive](https://github.com/stape-io/pipedrive-tag) tags.

## Useful Resources

- [Track users first last source medium using server Google Tag Manager](https://stape.io/blog/track-users-first-last-source-medium-using-server-google-tag-manager)

## Credits

This template was built from an idea by **Jannis Rothe**, Data and Analytics Specialist at DNM Digital, one of the winning ideas of the Stape Relay 2026 GTM Templates Competition.

## Open Source

Channel Flow Tag for GTM Web Container is developed and maintained by [Stape Team](https://stape.io/) under the Apache 2.0 license.

### GTM Gallery Status
🔴 Not listed
