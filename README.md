# AUREA STREAM

Aplicación web estática para GitHub Pages. Conserva los catálogos de películas, series, anime y novelas, y añade TV en vivo mediante una lista M3U compartida desde el propio repositorio.

## TV en vivo: cómo administrar los canales

La lista principal se administra desde **`data/live-tv.m3u`**. No se importa desde el navegador ni se guarda como contenido privado del visitante. El archivo forma parte del repositorio y todos los usuarios reciben la misma lista publicada. También se genera `assets/js/live-tv-data.js` como respaldo de lectura para previsualizar el proyecto al abrir `index.html` con `file://`, porque Chrome y otros navegadores bloquean la lectura de archivos locales mediante `fetch`. Al publicar en GitHub Pages, se usa primero el M3U de `data/`; si no está disponible, se utiliza el respaldo integrado.

Para agregar, quitar o cambiar canales:

1. Abre la carpeta `data` de este proyecto en tu repositorio de GitHub.
2. Edita `live-tv.m3u`.
3. Agrega cada canal con este formato:

```m3u
#EXTINF:-1 tvg-logo="https://sitio.com/logo.png" group-title="Deportes",Nombre del canal
https://servidor.com/stream/playlist.m3u8
```

4. Guarda los cambios con **Commit changes**. GitHub Pages publicará la lista actualizada para todos.

Puedes organizar canales con `group-title`, poner su logo con `tvg-logo` y el nombre después de la coma. La sección TV en vivo crea automáticamente filtros por categoría.

## Reproducción

Los enlaces HLS `.m3u8` se reproducen en el reproductor de AUREA usando reproducción HLS del navegador (hls.js en navegadores compatibles y HLS nativo donde está disponible). La reproducción depende de que el servidor de cada canal esté activo y permita solicitudes desde el dominio de AUREA (CORS); algunos enlaces pueden dejar de funcionar o tener restricciones geográficas, de origen o de sesión.

## Publicación

Sube el contenido completo conservando las carpetas y rutas. En GitHub Pages, `index.html`, `assets/` (incluido `assets/js/live-tv-data.js`) y `data/live-tv.m3u` deben quedar en la misma raíz publicada. Para que la lista compartida siempre esté actualizada, edita `data/live-tv.m3u`; el archivo JS es solo un respaldo para la vista local.
