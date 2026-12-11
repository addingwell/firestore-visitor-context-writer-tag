# Firestore Visitor Context Writer by Addingwell

A Google Tag Manager **Server-Side** tag template that keeps one Firestore document per visitor: GA4 client IDs, email hash, the last ad click per platform with its session attributes and landing device, consent, user data, landing page and UTMs.

It is the writing half of the **Firestore Visitor Context** pair. The [Firestore Visitor Context Reader](https://github.com/addingwell/firestore-visitor-context-reader-variable) variable reads the document back on later events, for example an offline conversion, and adds it to event data as `aw_visitor_context`. Tags such as [Data Manager API Conversions](https://github.com/addingwell/data-manager-api-conversions-tag) then send the click IDs, consent and user data with the conversion.

![Overview: the website's GA4 hits feed the Firestore Visitor Context Writer tag, which reads Firestore only on ad click landings and email events, writes only when something changed, and keeps one aw_visitor_context document per browser and per email; an aw_fsvc cookie remembers browsers already linked](./overview.svg)

## Features

- **One document per visitor** in the `aw_visitor_context` collection of the project's `(default)` Firestore database: a `cid_` document per browser (GA4 client ID) and an `em_` document per email (SHA-256). When a browser's visitor gives an email, the browser document becomes an alias of the email document, so one person's devices share one history.
- **Last ad click per platform**:
  - `ad_click.google_ads`: `gclid`, `gbraid`, `wbraid`, `dclid`, with the six Google Ads session attributes (`gad_source`, `gad_campaignid`, landing page URL, referrer and user agent, session start time).
  - `ad_click.meta`: `fbclid`.
  - Each click keeps its `landing_device` (user agent, and IP address only when you choose to store it).
- **Minimal requests**: Firestore is read only on ad click landings (click ID or `gad_` parameter in the URL) and on events carrying an email. It is written only when something significant changed: a new click, email, user data, UTM values, consent or client ID. A reload of the landing page costs one read and no write.
- **Consent**: Google Consent Mode (default) or one setting per category. Without Analytics consent nothing is stored. Without Advertising consent click IDs are not stored and are removed from the stored landing URL. Without User data consent the email, user data and IP address are not stored.
- **Privacy options**: user data hashed by default (Google's enhanced conversions normalization), IP address and user ID not stored by default, Gmail addresses normalized before hashing.
- **Retention** through a Firestore TTL policy on `expire_at`.
- **Conflict-safe**: commits use Firestore preconditions and retry on a concurrent write.
- **Status logs** in the Preview console, never in production and never with a raw email.

## Prerequisites

1. **Firestore** in Native mode, `(default)` database. The tag always uses this database and the `aw_visitor_context` collection.
2. A **TTL policy** on collection group `aw_visitor_context`, field `expire_at`. We also recommend single-field index exemptions for `expire_at`, `last_page`, `landing` and `utm` (keep the index on `alias_of`).
3. The sGTM service account needs the **Cloud Datastore User** role on the Firestore project. Outside Google Cloud, set `GOOGLE_APPLICATION_CREDENTIALS` on the tagging server.

## Configuration

| Field | Description |
| --- | --- |
| GCP project ID | The Google Cloud project holding the Firestore database. Use the same value in the Reader variable. |
| Retention (days) | How long a visitor document is kept after it is created (1 to 3650 days), deleted by the TTL policy. Use the retention agreed with your DPO. |
| Email override | Optional. A raw or SHA-256-hashed email, usually a variable. Otherwise the email is read from event data: `user_data.sha256_email_address`, `user_data.email_address`, `user_data.email`, `email`. |
| Consent | *Read Google Consent Mode* (default) or *Set consent for each category*: Analytics, Advertising, User data and Ad personalization, each granted, denied or a variable. |
| When consent is missing | *Treat as denied* (recommended, default) or *Treat as granted*. |
| Store the whole user data object | `true` (default) stores email, phone and first address in `identity.user_data`; `false` keeps only the hashed email. |
| Hash user data before storing | `true` (default) normalizes and SHA-256 hashes email, phone, first name, last name and street. City, region, postal code and country stay in clear. |
| Visitor IP address with each ad click | *Don't store* (default), *Store anonymized IP* or *Store full IP*. Needs Advertising and User data consent. |
| Store the user ID | `false` (default). `true` stores event data `user_id` in `identity.user_id`. |
| Logs | Log to the console during debug and preview (default), or not at all. |

## Triggers

Fire the tag on:

- GA4 page views and key events: Client Name equals `GA4` and Event Name matches `page_view|generate_lead|sign_up|login|begin_checkout|add_payment_info|purchase`;
- any event carrying an email (`user_data.email_address` or `user_data.sha256_email_address`).

Click IDs are read from the page URL only, not from cookies. The page view sent when the consent banner is accepted carries the landing URL, so clicks are captured there. The client ID comes from the `cid` parameter of the incoming GA4 request.

If a downstream tag needs the data written by the current event, set the Writer as its setup tag.

## The `aw_fsvc` cookie

`aw_fsvc` lets the tag skip Firestore when a logged-in visitor's data has not changed.

- **Content**: the first 24 hex characters of a SHA-256 hash of a version tag, the email document ID (`em_` + the email's SHA-256), the client ID document ID (`cid_…`), the event's user data (normalized, without its timestamp), the user ID when stored, and the four consent signals. The cookie never holds the email or its hash.
- **Use**: on a later email event without a click ID in the URL, the tag compares the cookie with a freshly computed value. When they match, nothing changed and no Firestore request is made. The value is never sent anywhere or stored server-side.
- **When it is set**: only after a successful Firestore write or no-change read on an event carrying an email, so only with Analytics and User data consent.
- **Attributes**: first-party, HttpOnly (not readable by page scripts), Secure, SameSite=Lax, 30 days. Name and lifetime are fixed.
- **Privacy note**: the value is derived from the email hash and the client ID and stays the same for that person in that browser until their data or consent changes. Treat it as pseudonymous data, not anonymous data. It cannot be reversed into the email.

## Testing

1. After import, open the template and run its tests in the **Tests** tab.
2. In Preview, land on the site with a real click ID (a test URL like `?gclid=123` is ignored: click IDs must be 10 to 256 characters).
3. Check the tag's requests and logs in the Preview console, and the document in the Firestore console.

Before go-live, check that:

- event data contains `user_agent` and `ip_override`, or that the request's remote address is the visitor's IP and not a proxy's, if you store the landing device;
- the consent signals read from Consent Mode match your CMP's choices.

## Documentation

Full setup guide: [English](https://docs.addingwell.com/en/firestore-visitor-context) · [Français](https://docs.addingwell.com/fr/firestore-visitor-context).

## Support

Open an [issue](../../issues) or contact [support@addingwell.com](mailto:support@addingwell.com).

## Open Source

The Firestore Visitor Context Writer is developed and maintained by [Addingwell](https://www.addingwell.com) under the Apache 2.0 license.
