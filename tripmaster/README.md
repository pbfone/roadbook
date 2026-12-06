# Rally Trip (tripmaster)

PWA independiente: velocidad, CAP por GPS (con CAP objetivo y desviación), parcial con corrección ±, total, alarma de límite de velocidad, wake lock y modo día.

- URL: `https://pbfone.github.io/roadbook/tripmaster/` (GitHub Pages desde `main`).
- Prueba sin coche: añadir `#sim` a la URL.
- Al cambiar la app, subir la versión de caché en `tripmaster/sw.js` (`rallytrip-vN`).
- Cada SW solo borra sus propias cachés (`rbgps-*` / `rallytrip-*`), comparten origen.
