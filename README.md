# Sailor Victory Day Discount Scanner — Android APK

These files build an Android APK on GitHub (no PC software needed). The same files also work as a website on GitHub Pages.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app (discount lists and rules included) |
| `xlsx.full.min.js`, `zxing.min.js` | Excel reader and camera barcode reader |
| `icon-*.png`, `manifest.json`, `sw.js` | App icons and install/offline files |
| `package.json`, `capacitor.config.json` | Android app settings |
| `build.yml` | The GitHub build recipe |

## Build the APK

1. Create a new repository on GitHub (for example `discount-scanner`).
2. **Add file → Upload files**, drag in **all** the files, click **Commit changes**.
3. **Add file → Create new file**. In the name box type exactly: `.github/workflows/build.yml`
   (typing the `/` makes the folders). Open `build.yml` from this zip, copy everything, paste it, and click **Commit changes**.
4. Open the **Actions** tab. "Build Android APK" starts by itself (about 5–8 minutes). Wait for the green tick.
5. Download the APK:
   - Right side of the repository → **Releases** → newest → `Sailor-Discount-Scanner.apk`, or
   - **Actions** → the finished run → **Artifacts** → `Sailor-Discount-Scanner-APK` (a zip with the APK inside).

## Install on the phone

Open the APK on the phone. If Android asks, allow **Install unknown apps** for your browser or file manager. The first time you tap **Scan with camera**, allow camera permission.

## Updating

Upload the changed `index.html` again (Add file → Upload files → Commit). A new APK is built automatically; install it over the old one.
