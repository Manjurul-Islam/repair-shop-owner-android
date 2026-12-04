# Benchly Owner App (Android)

The Benchly repair-shop owner portal as a native Android app, built with [Capacitor](https://capacitorjs.com).
The screens come from the web portal ([repair-shop-owner-portal](https://github.com/Manjurul-Islam/repair-shop-owner-portal)),
included here as the `portal/` git submodule, so the web and the app share one codebase.

In the app the portal switches to a native layout (`css/app.css`, `js/app.js` in the portal, active under `html.is-app`):
top app bar, bottom navigation, floating New Repair button, a More sheet, full-screen detail pages, bottom-sheet dialogs,
the Android back button, haptics, safe areas and a navigation rail on tablets.

## Requirements

- Node.js 20+
- JDK 21 and the Android SDK (platform 37, build-tools), with `JAVA_HOME` and `ANDROID_HOME` set
- `android/local.properties` containing `sdk.dir=/path/to/Android/sdk` (not committed)

## Build

```bash
git clone --recurse-submodules https://github.com/Manjurul-Islam/repair-shop-owner-android.git
cd repair-shop-owner-android
npm install
npm run apk            # -> android/app/build/outputs/apk/debug/app-debug.apk
npm run install-apk    # install on a connected device or emulator
```

Pull the latest portal before a build:

```bash
npm run portal:update && npm run apk
```

To build from a local portal checkout instead of the submodule: `PORTAL_DIR=../quickfix-saas npm run apk`.

## How the build works

`scripts/sync-www.mjs` reads `portal/index.html`, concatenates and minifies the portal's stylesheets and scripts
(in load order) into one `www/app.css` and one `www/app.js` with esbuild, bundles the Inter font, and writes an
app-only `www/index.html` with `class="is-app"`. Capacitor copies `www/` into the Android project.

## Project layout

| Path | What |
|---|---|
| `portal/` | Web portal (submodule) |
| `android/` | Native Android project (icon, splash, theme, manifest) |
| `assets/` | Bundled font |
| `scripts/sync-www.mjs` | Builds `www/` from the portal |
| `scripts/perf.mjs`, `trace.mjs`, `profile.mjs` | Performance probes over the WebView debugger |
| `capacitor.config.json` | App id `com.benchly.portal`, plugins |

## Performance checks

With a debug build running: `adb forward tcp:9333 localabstract:webview_devtools_remote_$(adb shell pidof com.benchly.portal)`, then `npm run perf`.

## Data

The app stores the workspace on the device (same as the web portal in a browser). Phones and the web portal
won't share records until a shared backend is added.

## Release builds

Release signing keys are created and kept by the owner and are never committed (`*.jks`, `*.keystore`,
`keystore.properties` are ignored).
