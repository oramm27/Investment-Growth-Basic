# Savings Growth — App Inventor project (sideload)

`SavingsGrowth.aia` is a ready-to-import MIT App Inventor project that wraps the
Savings Growth Projection app. The app itself is bundled inside the project as
`assets/index.html`, so the resulting APK works fully offline.

## Build the APK

1. Download `SavingsGrowth.aia` from this branch (open the file on GitHub and use
   the Download button, or fetch the raw file).
2. Go to https://appinventor.mit.edu and sign in with your Google account.
3. **Projects → Import project (.aia) from my computer** → choose `SavingsGrowth.aia`.
4. Open the imported **SavingsGrowth** project → **Build → App (save .apk to my computer)**.
5. On your Android phone: allow installs from unknown sources, open the APK, install.

## How it works

- A single `WebViewerApp` component fills the screen and loads
  `file:///android_asset/index.html` (the bundled copy of the app).
- The bundled HTML is identical to `index.html` on `main`, except the
  service-worker registration and web-app manifest link are removed — those only
  apply when the app is hosted on the web.
- Building in your own App Inventor account means the APK is signed with your
  account's key, so future versions you build will update cleanly over the top.

## Optional: live version instead of bundled

Select `WebViewerApp` in the Designer and set its `HomeUrl` property to
`https://oramm27.github.io/Investment-Growth-Basic/` instead. The app then loads
from the website, needs internet, and updates automatically whenever `main`
changes — no need to rebuild the APK.
