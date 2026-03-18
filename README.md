# Calculadora TIR — PWA

## Archivos incluidos
- `index.html` — la app completa
- `manifest.json` — configuración PWA
- `sw.js` — service worker (funciona offline)
- `icon-192.png` / `icon-512.png` — íconos de la app

## Cómo publicar en GitHub Pages (gratis)

1. Creá una cuenta en https://github.com si no tenés
2. Creá un repositorio nuevo (ej: `calctir`), público
3. Subí los 5 archivos (index.html, manifest.json, sw.js, icon-192.png, icon-512.png)
4. Andá a Settings → Pages → Source: seleccioná `main` branch → Save
5. En unos minutos tu app va a estar en:
   `https://TU_USUARIO.github.io/calctir/`

## Instalar en Android como app

1. Abrí la URL en **Chrome** en tu Android
2. Tocá el menú (3 puntos) → **"Agregar a pantalla de inicio"**
3. Confirmá → ¡aparece el ícono en tu pantalla como una app!

- Funciona **sin conexión** gracias al service worker
- Se abre **sin barra del navegador**, pantalla completa
- Se puede compartir la URL para que otros también la instalen
