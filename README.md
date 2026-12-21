# Samsung IPTV (Android)

Kotlin + Jetpack Compose + AndroidX Media3 ExoPlayer (1.11.0) IPTV player & manager, preloaded with your M3U8 playlists.

## Features

- **Preloaded Playlists** (`app/src/main/assets/playlists/`):
  - TV Channels (199) + `TV.xml` EPG
  - TV + Live Events (785) + `TV.xml` EPG
  - IPTVcat US List (300)
  - USA Quick List (28)
- **Full Format & Header Support**: HLS (`.m3u8`), DASH (`.mpd`), raw MPEG-TS (`.ts`), MP4/MKV, plus per-stream `Referer`, `Origin`, and `User-Agent` headers.
- **Add / Manage Sources**: Remote M3U/M3U8 URLs, Xtream Codes login, and direct phone file import (`.m3u`/`.m3u8`).
- **XMLTV EPG**: Supports both uncompressed `.xml` and compressed `.xml.gz` guides.
- **Samsung Phone Experience**: AMOLED dark theme, landscape fullscreen, channel zapping, Favorites, Search, and Picture-in-Picture (PiP).

## Build & Install on Your Samsung Phone

### Option A: Android Studio (USB or Wireless Debugging)

1. Unzip `SamsungIPTV_Android.zip` and open the `SamsungIPTV` folder in Android Studio.
2. Wait for Gradle sync to finish.
3. On your Samsung phone, enable **Settings > Developer options > USB debugging** (or **Wireless debugging**).
4. Click **Run** to install directly on the phone, or choose **Build > Build Bundle(s) / APK(s) > Build APK(s)** to get `app-debug.apk`.

### Option B: Cloud APK Build via GitHub Actions (No Android Studio Needed)

1. Push the unzipped `SamsungIPTV` folder to a GitHub repository.
2. Open the **Actions** tab, select **Build Android APK**, and download the `SamsungIPTV-debug-apk` artifact onto your Samsung phone.
