# Lumo Quest — Los seis reinos

Juego original de plataformas retro, versión 1.0. HTML5 Canvas, sin dependencias externas ni servidor de aplicaciones.

## Publicar en GitHub Pages desde el celular
1. Crear un repositorio público llamado `lumo-quest` en https://github.com/new (opcional: inicializar con README).
2. Extraer el ZIP y subir `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png` e `icon-512.png` directamente a la raíz del repositorio mediante **Add file → Upload files**. No subir el ZIP sin extraerlo. Este README es opcional.
3. Confirmar con **Commit changes** en `main`.
4. Abrir **Settings → Pages**. Elegir **Deploy from a branch → main → / (root) → Save**.
5. Cuando GitHub indique que está publicado, abrir `https://TU-USUARIO.github.io/lumo-quest/`.
6. En Chrome Android, menú de tres puntos → Agregar a pantalla principal / Instalar aplicación, si aparece. La caché permite jugar sin internet después de que el service worker haya instalado los archivos correctamente.

## Controles
- Izquierda y derecha: flechas táctiles o teclado.
- SALTO: Z, espacio o flecha arriba. Mantener para saltar más alto.
- PODER: X o Shift. Mantener para correr y, con el poder solar, lanzar proyectiles.
- P o Esc: pausa. Botones superiores: sonido, pantalla completa y pausa.

## Mecánicas
Seis reinos con terreno, enemigos, obstáculos, monedas, escudo, poder solar, vidas extra, puntos de control y dos guardianes. Salta sobre enemigos o dispara con el poder solar. Se desbloquea el reino siguiente al terminar el anterior. El navegador guarda el reino desbloqueado, récord y preferencias de sonido localmente. No guarda el punto exacto de una partida en curso. No incluye anuncios, cuentas ni recopila datos.

## Pruebas
JavaScript validado y comprobaciones de menú, movimiento, salto, pausa y transiciones de los seis reinos en Chromium con tamaños de pantalla móvil vertical y horizontal. No se ha realizado todavía una partida completa de principio a fin en un teléfono real. La instalación PWA y el funcionamiento offline requieren validar la publicación HTTPS.
