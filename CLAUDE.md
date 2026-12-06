# Roadbook GPS

App web sin conexión (PWA) para rallys todoterreno: roadbook electrónico con trip GPS, viñetas recortadas de las fotos, modo piloto/copiloto, proyección a CAP en dunas y exportación GPX.

- Se publica con GitHub Pages desde `main` (raíz): `index.html`, `sw.js`, `manifest.json`, `icon.png`.
- `index.html` = `src/template.html` con `__SEED__` sustituido por el JSON de la etapa (`{state, images}`) y envuelto en un documento HTML con el `<link rel="manifest">`.
- Al cambiar la app, subir la versión de caché en `sw.js` (`rbgps-vN`) para que los dispositivos cojan la nueva.
- La lectura de fotos solo funciona dentro de claude.ai (capacidad `sample`); la app instalada importa la etapa con «Importar etapa».
- Idioma de la interfaz y de las respuestas: español.
