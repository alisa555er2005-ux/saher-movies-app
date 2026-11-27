# ساحر موفيز (Saher Movies) Android app

Made by الساحر 🧙‍♂️ (صنعه الساحر).

A native Android shell around the Saher Movies web app (https://alisa555er2005-ux.github.io/saher-movies/).

- Loads the live site in a WebView, so site updates show up in the app with no new APK.
- Dark theme, animated splash, "عن الساحر" About screen, offline "no internet" page.
- Plays everything the site plays inside the app (official YouTube episodes, Internet Archive films), with fullscreen video.
- A download button appears only for Internet Archive items whose license metadata says public domain or Creative Commons. It never downloads YouTube content.
- Movie data from TMDB. This product uses the TMDB API but is not endorsed or certified by TMDB.

Build: run the "build-saher-movies-app" workflow in GitHub Actions. It builds a debug APK and publishes it as a GitHub Release.

License: MIT, see LICENSE.
