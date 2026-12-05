# RAPID — versión CrazyGames

Esta carpeta contiene el juego con el SDK v3 de CrazyGames integrado.

- Anuncios recompensados reales mediante `CrazyGames.SDK.ad.requestAd('rewarded', …)` (botón «VER ANUNCIO · CONTINUAR»).
- Audio silenciado mientras dura el anuncio; el premio solo se da en `adFinished`. Si no hay anuncio (`adError`) se muestra «Anuncio no disponible ahora».
- `gameplayStart()` / `gameplayStop()` al empezar y terminar cada partida.
- Sin PWA ni service worker (el portal aloja el juego).

## Subida
1. Developer Portal de CrazyGames → crear juego.
2. Comprimir el CONTENIDO de esta carpeta (index.html en la raíz del zip, sin la carpeta contenedora ni este README) y subirlo.
3. Probar en la vista previa (crazygames.com/preview) y enviar a revisión.

Prueba local: servir con `python3 -m http.server` y abrir http://localhost:8000 (el SDK entra en modo «local»: los anuncios se sustituyen por un texto superpuesto).
