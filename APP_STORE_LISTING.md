# Palette Pal: App Store listing

Everything to copy into App Store Connect. Character limits are in brackets.

## App information

| Field | Enter |
|---|---|
| Name (30) | Palette Pal: Paint by Numbers |
| Subtitle (30) | Trace it, mix it, paint it |
| Primary category | Graphics & Design |
| Secondary category | Entertainment |
| Content rights | No, it does not contain, show or access third-party content |
| Age rating | Answer **Yes** to any question about advertising, and **None** or **No** to everything else |

If the name is taken, try `Palette Pal - Paint by Numbers` or `Palette Pal: Paint & Mix`.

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
| Description | Remove all adverts from Palette Pal, for good. |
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

Palette Pal turns your favourite photos into paintings you can actually paint.

MAKE A PATTERN
Choose a photo and Palette Pal turns it into a numbered paint-by-numbers outline. Pick from 4 to 40 colours, choose bold shapes or extra fine detail, and decide whether edges are sharp or soft. Pinch to zoom into the pattern, switch between the outline, coloured and original views, and save the outline to your photos.

TRACE IT ONTO YOUR CANVAS
Prop your iPhone above your canvas and Palette Pal lays the pattern over the live camera view. Drag, pinch and twist it into place, fade it in and out, and lock it. Once it's locked, zoom in to see the lines clearly on your canvas as you paint.

MIX EVERY COLOUR
Tell Palette Pal which paints you own and it works out the percentages to mix any colour, using a paint mixing model that behaves like real pigment rather than screen colour. Mix with up to 5 paints, see the result side by side with the colour you want, and get the recipe in parts too.

- Pick colours straight from your pattern, each with its number and name
- Type a HEX or RGB colour, or use the colour picker
- Point your camera at a colour to read it, with a white balance step for truer readings

YOUR PAINTS
Add paints by HEX, RGB or camera, or choose them from popular ranges including Winsor & Newton, Daler-Rowney, Liquitex, Golden, Royal Talens, Reeves and Crawford & Black.

YOUR PHOTOS STAY YOURS
No account needed, and your photos never leave your iPhone.

FREE, WITH ADS
Palette Pal is free with adverts. A one-off "Remove ads" purchase turns them off for good.

Paint range colours are close on-screen matches, not official manufacturer values. Palette Pal is not affiliated with any paint brand.

**Keywords (100)**

colour mixing,color mixer,acrylic,oil,canvas,trace,tracing,art,hobby,hex,rgb,outline,sketch,brush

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

The app currently uses Google's **test** ads, so you can try it safely in TestFlight. Before you submit:

1. Sign in at [admob.google.com](https://admob.google.com), add an **iOS** app called Palette Pal, and link it to the App Store once it's live (you can add it as "not published yet" first).
2. Copy the **App ID** (it contains a `~`) into `ADMOB_APP_ID` in `codemagic.yaml`.
3. Create a **Banner** ad unit and copy its ID (it contains a `/`) into `bannerId` near the bottom of `www/index.html` (search for `ADS = {`).
4. In AdMob, go to **Privacy & messaging** and create a **European regulations (GDPR)** message, and an **IDFA explainer** message, for the app. The app shows these automatically.
5. Never tap your own live adverts: AdMob can suspend accounts for it. Add your iPhone as a test device in AdMob under **Settings > Test devices**.
