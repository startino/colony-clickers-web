# colony-clickers-web

Public deploy surface for **Colony Clickers** (ADR S0002). This repo SERVES compiled
outputs; the private `startino/colony-clickers` repo BUILDS them via GitHub Actions:

- **Web build** → GitHub Pages (`gh-pages` branch root) at https://startino.github.io/colony-clickers-web/
- **Android APK** → Release asset `colony-clickers.apk` under the moved `latest` tag

Do not commit source here — only the publish workflow pushes compiled artifacts.
