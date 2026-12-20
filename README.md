# Basta Zape

Versión para celular del juego electrónico ¡Basta!

- Juego: `app/src/main/assets/index.html` (HTML + JavaScript, funciona sin internet)
- App Android: WebView que carga el juego (`MainActivity.java`)
- Cada `git push` a `main` compila el APK con GitHub Actions y lo publica en Releases.
- Versión: se cambia en `app/build.gradle` (`versionName` y `versionCode`).
