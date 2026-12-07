# Rally Trip (tripmaster)

PWA independiente: rumbo GPS y velocidad (alarma >90 km/h) y botón «CAP + km» que guía a un punto proyectado desde la posición actual (corrección izq/dcha, distancia restante, aviso de llegada).

- URL: `https://pbfone.github.io/roadbook/tripmaster/` (GitHub Pages desde `main`).
- Prueba sin coche: añadir `#sim` a la URL.
- Al cambiar la app, subir la versión de caché en `tripmaster/sw.js` (`rallytrip-vN`).
- Cada SW solo borra sus propias cachés (`rbgps-*` / `rallytrip-*`), comparten origen.
