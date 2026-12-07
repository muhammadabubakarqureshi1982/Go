# GoDrive — Fleet & Driver Hisab (Mobile APK Package)

Yeh zip file aap ke **GoDrive_Fleet_Hisab_Latest.html** ka mobile APK-ready bundle hai.

## Is Zip Ke Andar Kya Hai?
1. `index.html` — Aapki complete GoDrive Hisab web app (clean & PWA manifest ready).
2. `manifest.webmanifest` — Phone Chrome mein "Add to Home screen" / PWA installation ke liye.
3. `capacitor.config.json` — Android app ID (`com.godrive.fleethisab`) aur app name (`GoDrive Hisab`) configuration.
4. `.github/workflows/build-apk.yml` — GitHub par upload karne ke baad automatic APK build workflow.

## Mobile Par APK Kaise Banayein?
1. Is zip file ko apne mobile mein extract karein.
2. GitHub par ek **Public** repository banayein.
3. `index.html`, `manifest.webmanifest`, `capacitor.config.json`, aur `.github/workflows/build-apk.yml` upload kar ke **Commit changes** dabayein.
4. **Actions** tab mein ja kar build complete hone ke baad **Artifacts** se `GoDrive-Hisab-APK` download karein.
