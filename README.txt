ALABANZAS PRO
=============

Contenido:
- index.html: aplicación web estática, adaptable a móvil y escritorio.

Publicar en GitHub Pages:
1. Crea un repositorio público en GitHub.
2. Sube index.html a la raíz del repositorio.
3. En Settings > Pages, selecciona Deploy from a branch.
4. Elige la rama main y la carpeta /(root), y guarda.
5. Espera a que GitHub Pages publique el sitio.

Limitaciones importantes:
- No incluye un catálogo universal precargado. Sin API ni backend, una web estática no puede consultar y sincronizar de forma fiable todos los servidores musicales.
- La búsqueda ofrece accesos a resultados públicos; la reproducción de YouTube se realiza con el iframe oficial dentro de la app cuando el video permite inserción.
- Algunos videos bloquean la reproducción incrustada por decisión del titular.
- No se descargan ni extraen videos protegidos de YouTube u otros servicios. La descarga directa depende de que el archivo sea descargable, el servidor lo permita y tengas autorización.
- Los archivos seleccionados se reproducen localmente y no se suben.
- El avatar es un asistente de reglas programadas, no una IA conversacional conectada.
- Favoritos persistentes y catálogo remoto no están implementados; la app funciona sin cuenta, API ni base de datos.

Actualización - catálogo sugerido:
- Nueva sección "Sugeridas" con intento de mostrar dentro de la app catálogos externos de himnos instrumentales de dominio público y pistas gospel CC0.
- Los proveedores pueden bloquear la inserción en iframe. En ese caso se ofrece el enlace oficial como alternativa; no se puede garantizar que todos los sitios permitan reproducción incrustada.
- Videos sugeridos: la app usa el reproductor oficial incrustado de YouTube cuando el video permite inserción; no descarga el video.
