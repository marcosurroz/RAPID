# RAPID — Endless Highway

## Opción A · Instalar como app (PWA, la más rápida)
1. Sube el contenido de esta carpeta a cualquier hosting HTTPS estático (Netlify Drop, GitHub Pages, Vercel, Cloudflare Pages). Los archivos van en la raíz: index.html, manifest.webmanifest, sw.js y la carpeta icons/.
2. Abre la URL en el móvil.
   - Android (Chrome): menú ⋮ → "Instalar app".
   - iPhone (Safari): botón Compartir → "Añadir a pantalla de inicio".
3. Se abre a pantalla completa, en vertical, con icono propio y funciona sin conexión.

Nota: no funciona abriendo index.html directamente desde el sistema de archivos; el service worker exige HTTPS (o localhost).

## Opción B · App nativa para Google Play / App Store (Capacitor)
Requiere Node.js, Android Studio (Android) y Xcode en un Mac (iOS).
1. `cd native && mkdir www`
2. Copia a `native/www/` los archivos: index.html, manifest.webmanifest, sw.js y icons/
3. `npm install`
4. `npx cap add android` y/o `npx cap add ios`
5. `npx cap sync` y después `npx cap open android` / `npx cap open ios` para compilar y firmar.
6. Cambia `appId` en capacitor.config.json por el tuyo (p. ej. com.tuempresa.rapid).

## Anuncios reales
El botón «VER ANUNCIO · CONTINUAR» usa un anuncio simulado. En la función `showRewardedAd(cb)` de index.html hay que llamar al SDK real (por ejemplo AdMob con el plugin de Capacitor) y ejecutar `cb()` solo cuando el usuario haya visto el anuncio completo.
