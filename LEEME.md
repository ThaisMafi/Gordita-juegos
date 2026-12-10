# Gordita: Juegos (web PWA)

Carpeta lista para subir. No necesita instalar nada ni compilar: es una web estática que funciona sin conexión.

Archivos: `index.html` (la app), `manifest.webmanifest` y `icons/` (para que se instale como app en el iPad) y `sw.js` (lo guarda para usarlo sin internet).

## 1. Subir a GitHub (desde el navegador, sin instalar nada)
1. Entra en github.com con tu cuenta y pulsa **+ › New repository**.
2. Nombre: `gordita-juegos`. Déjalo en **Public** (Vercel y GitHub Pages gratis lo necesitan así o con cuenta enlazada). Pulsa **Create repository**.
3. En la página del repositorio pulsa **uploading an existing file**.
4. Descomprime el zip y arrastra **el contenido** de la carpeta (index.html, manifest.webmanifest, sw.js, LEEME.md y la carpeta icons), no la carpeta contenedora.
5. Abajo, **Commit changes**.

## 2. Publicarlo (elige una)
**Vercel (la opción de tu amigo)**
1. vercel.com › entra con tu cuenta de GitHub › **Add New… › Project**.
2. Elige `gordita-juegos` › **Import**.
3. No cambies nada (Framework Preset: *Other*) › **Deploy**.
4. En un minuto tendrás una dirección tipo `gordita-juegos.vercel.app`.

**GitHub Pages (sin cuenta nueva)**
1. En el repositorio: **Settings › Pages**.
2. Source: *Deploy from a branch*, rama `main`, carpeta `/ (root)` › **Save**.
3. A los 1-2 minutos: `https://TU-USUARIO.github.io/gordita-juegos/`.

## 3. En el iPad
1. Abre la dirección en **Safari**.
2. **Compartir › Añadir a pantalla de inicio**. Se abre a pantalla completa, sin barra del navegador.
3. Ábrela una vez con internet; después funciona sin conexión.
4. Para que la niña no salga de la app: **Ajustes › Accesibilidad › Acceso guiado**, actívalo y, dentro de la app, pulsa tres veces el botón lateral.

## 4. Cambiar la voz
Ajustes › Accesibilidad › Contenido hablado › Voces › Español: elige una y descarga la versión *Mejorada* o *Premium*. La app elige sola la mejor voz en español.

## 5. Actualizar cuando te pase una versión nueva
En GitHub: abre el repositorio › **Add file › Upload files** › arrastra los archivos nuevos (sustituyen a los antiguos) › Commit. Vercel/Pages se actualizan solos. En el iPad, cierra la app del todo y ábrela dos veces para que coja la versión nueva.
