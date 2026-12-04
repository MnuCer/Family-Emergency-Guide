# Install Family Emergency Toolkit

## Recommended: offline PWA
1. In the GitHub repository, enable **Settings > Pages > Source: GitHub Actions**.
2. Open the published Pages address once while online.
3. Android Chrome: menu > **Install app** or tap the Install button.
4. iPhone Safari: Share > **Add to Home Screen** > **Open as Web App**.
5. Open every major page once, then enable Airplane Mode and verify the app reopens.

The GitHub server is needed only for initial installation and optional updates. The service worker stores every toolkit page, script, style and icon locally. Maps, Kiwix libraries, radio apps and external guides are separate downloads.

## Why no self-extracting installer for both phones?
- iPhone does not allow an emailed ZIP/script to install an app or create a Home Screen icon.
- Android blocks silent installation and automatic shortcut placement from an emailed archive.
- A signed Android APK is possible, but it is Android-only and recipients must approve sideloading. The PWA is the same codebase and supports both platforms.

## GitHub repository
https://github.com/MnuCer/Family-Emergency-Guide
