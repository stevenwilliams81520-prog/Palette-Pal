# Canvas Kit: App Store listing

Everything to copy into App Store Connect. Character limits are in brackets.

## App information

| Field | Enter |
|---|---|
| Name (30) | Canvas Kit: Paint by Numbers |
| Subtitle (30) | Trace it, mix it, paint it |
| Primary category | Graphics & Design |
| Secondary category | Entertainment |
| Content rights | No, it does not contain, show or access third-party content |
| Age rating | Answer **Yes** to any question about advertising, and **None** or **No** to everything else |

Renamed from "Canvas Kit: Paint by Numbers" in version 1.0.1, as another colour mixing app already uses the Canvas Kit name.

## Pricing

App: Free, all countries.

## In-App Purchase: Remove ads

Create this under **Monetization > In-App Purchases**, then add it to version 1.0 before you submit (the first purchase must be reviewed with the app).

| Field | Enter |
|---|---|
| Type | Non-Consumable |
| Reference name | Remove ads |
| Product ID | `com.stevenwilliams.palettepal.removeads` (must match exactly) |
| Price | £1.99 (UK), and let Apple set the other countries |
| Display name | Remove ads |
| Description | Remove all adverts from Canvas Kit, for good. |
| Review screenshot | `store/iap-review-screenshot.png` |
| Review notes | Tap "Remove ads" at the top of the Picture tab. "Restore purchase" is in the same panel. |

Before in-app purchases work at all, the **Paid Apps Agreement** must be active (Business section, with bank and tax details filled in).

## App privacy

| Field | Enter |
|---|---|
| Privacy policy URL | https://github.com/stevenwilliams81520-prog/Palette-Pal/blob/main/PRIVACY.md |
| Data collection | **Yes, we collect data from this app** |

The adverts (Google AdMob) collect data, so the answers are based on [Google's AdMob disclosure guide](https://developers.google.com/admob/ios/privacy/data-disclosure). Your own photos and paints stay on the phone and aren't collected. Check Google's page again when you fill this in, as it's Google's SDK that decides this.

| Data type | Purposes | Linked to the user | Used for tracking |
|---|---|---|---|
| Location > Coarse Location | Third-Party Advertising, Analytics | No | No |
| Identifiers > Device ID | Third-Party Advertising, Analytics | No | Yes |
| Usage Data > Product Interaction | Third-Party Advertising, Analytics | No | No |
| Usage Data > Advertising Data | Third-Party Advertising, Analytics | No | Yes |
| Diagnostics > Crash Data | Analytics | No | No |
| Diagnostics > Performance Data | Third-Party Advertising, Analytics | No | No |

## Version 1.0

**Support URL**

https://github.com/stevenwilliams81520-prog/Palette-Pal/blob/main/SUPPORT.md

**Promotional text (170)**

Turn any photo into your own paint-by-numbers, trace it onto canvas with your camera, and find out exactly how to mix every colour from the paints you already own.

**Description (4000)**

Canvas Kit turns your favourite photos into paintings you can actually paint.

MAKE A PATTERN
Choose a photo and Canvas Kit turns it into a numbered paint-by-numbers outline. Pick from 4 to 40 colours, choose bold shapes or extra fine detail, and decide whether edges are sharp or soft. Pinch to zoom into the pattern and switch between the outline, coloured and original views. Save the outline to your photos or print it straight from your iPhone, ready to transfer or paint over.

TRACE IT ONTO YOUR CANVAS
No projector needed. Put your iPhone in a phone holder or stand above your canvas and it works like a modern camera lucida: Canvas Kit lays the pattern over the live camera view, so you can see exactly where each line goes. Drag, pinch and twist it into place, fade it in and out, and lock it. Once it's locked, zoom in to see the lines clearly on your canvas as you paint.

MIX EVERY COLOUR
Tell Canvas Kit which paints you own and it works out the percentages to mix any colour, using a paint mixing model that behaves like real pigment rather than screen colour. Mix with up to 5 paints, see the result side by side with the colour you want, and get the recipe in parts too.

• Pick colours straight from your pattern, each with its number and name
• Type a HEX or RGB colour, or use the colour picker
• Point your camera at a colour to read it, with a white balance step for truer readings

YOUR PAINTS
Add paints by HEX, RGB or camera, or choose them from popular ranges including Winsor & Newton, Daler-Rowney, Liquitex, Golden, Royal Talens, Reeves and Crawford & Black.

YOUR PHOTOS STAY YOURS
No account needed, and your photos never leave your iPhone.

FREE, WITH ADS
Canvas Kit is free with adverts. A one-off "Remove ads" purchase turns them off for good.

Paint range colours are close on-screen matches, not official manufacturer values. Canvas Kit is not affiliated with any paint brand.

**Keywords (100)**

colour,color,mixer,mixing,acrylic,oil,palette,tracing,projector,art,hobby,drawing,sketch,outline,hex

**Copyright**

2026 Steven Williams

## Screenshots

Upload the four images from the `store/screenshots` folder to the **6.9" iPhone** slot, in order 1 to 4. The app is iPhone-only, so no iPad screenshots are needed.

## App Review information

| Field | Enter |
|---|---|
| Sign-in required | No |
| Contact | Your name, phone number and email |
| Notes | No account needed. The app shows AdMob banner ads; "Remove ads" (top of the Picture tab) is a one-off non-consumable purchase, with "Restore purchase" in the same panel. Ads are hidden on the Trace tab so the camera view isn't covered. To try every feature: on Picture, choose any photo and tap Make pattern. On Paints, choose a range and add some colours. On Mix, tap a colour in "From your pattern". On Trace, start the camera, tap Lock position, then pinch to zoom. All processing happens on the device. |

## Export compliance

Already answered in the build (`ITSAppUsesNonExemptEncryption` is set to false), so App Store Connect won't ask.

## AdMob setup (before release)

The app's own AdMob IDs are already in the code (App ID in `codemagic.yaml`, banner ID in `www/index.html`). Still to do:

1. Once the app is live, link the AdMob app to its App Store listing (AdMob > Apps > App settings).
2. In AdMob, go to **Privacy & messaging** and create a **European regulations (GDPR)** message, and an **IDFA explainer** message, for the app. The app shows these automatically.
3. Never tap your own live adverts: AdMob can suspend accounts for it. Add your iPhone as a test device in AdMob under **Settings > Test devices**.

## Consent and tracking (Review Notes, from 1.0.1)

Add this to App Review Information > Notes:

Consent and tracking: the app never requests tracking itself. Google's User Messaging Platform shows the messages in this order. In the UK, EEA and Switzerland, the GDPR consent message appears first; Apple's App Tracking Transparency prompt is shown only if the user consents, and never after the user declines. Outside those regions, a short explainer is shown, then the App Tracking Transparency prompt. The consent message is shown automatically once per install; users can change their choice at any time with "Privacy settings" at the bottom of the Picture tab. To see the UK/EEA flow, review from a UK or EU region.
