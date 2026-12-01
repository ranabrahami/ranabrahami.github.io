# Skeasy links

Small public pages for the Skeasy ski app.

- `/meet/` opens a "meet me here" spot in Skeasy. The spot travels after the `#` in the
  link, so it is never sent to this site: the page reads it on the phone and hands it to the app.
- `/privacy/` is the app's privacy policy (linked from the App Store page and inside the app).
  Source text: the project's `launch/privacy-policy.md`; regenerate this page when it changes.
- `/support/` is the App Store support page.
- `/terms/` is the Terms of use (linked from the app's safety notice and footer). Source text: the
  ski-waze repo's `docs/terms-of-use.md`.
- `/credits/` is the map data and credits page, with `skeasy-ski-maps-odbl.zip`: the app's ski maps,
  derived from OpenStreetMap and offered under the ODbL. Source text: the project's `launch/credits.md`.
  Rebuild the zip from `app/assets/europe`, `app/assets/us` and the two graphs in `app/src/data` when
  a store version ships new maps.
- `/get/` is where "No Skeasy yet? Get it" on `/meet/` leads. It links to the App Store
  (https://apps.apple.com/app/id6832445414, live since 1 December 2026, outside the EU). Add Google
  Play there when the Android app ships, and drop the EU line once Skeasy is sold in the EU.
