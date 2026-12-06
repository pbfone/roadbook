# Roadbook GPS

App web sin conexión (PWA) para rallys todoterreno: roadbook electrónico con trip GPS, viñetas recortadas de las fotos, modo piloto/copiloto, proyección a CAP en dunas y exportación GPX.

- Se publica con GitHub Pages desde `main` (raíz): `index.html`, `sw.js`, `manifest.json`, `icon.png`.
- `index.html` = `src/template.html` con `__SEED__` sustituido por el JSON de la etapa (`{state, images}`) y envuelto en un documento HTML con el `<link rel="manifest">`.
- Al cambiar la app, subir la versión de caché en `sw.js` (`rbgps-vN`) para que los dispositivos cojan la nueva.
- La lectura de fotos solo funciona dentro de claude.ai (capacidad `sample`); la app instalada importa la etapa con «Importar etapa».
- Idioma de la interfaz y de las respuestas: español.

## Publicar una etapa
- Cada etapa es `stages/<id>.json` con `{state, images}` (mismo formato que el seed; sin `images.legend`). `state.pageKm` = por página, `[y0,y1]` en % de la altura de la foto del primer y último recuadro de km (para recortar las viñetas).
- Añadirla a `stages/index.json` (`id`, `name`, `file`, `notes`, `updated`); el orden es de más antigua a más nueva. Cambiar `updated` fuerza a los dispositivos a volver a descargarla.
- Los dispositivos la descargan solos al abrir la app con cobertura (o con «Buscar etapas publicadas») y pasan a la última de la lista.
