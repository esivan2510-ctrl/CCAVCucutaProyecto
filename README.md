# RECOIN PWA

PWA que envuelve la app **RECOIN - Banco de ideas comunitarias** (Google Apps Script) y se publica con GitHub Pages.

## Archivos

- `index.html`: contenedor que carga tu app de Apps Script en pantalla completa
- `manifest.json`: datos de instalación (nombre, colores, iconos)
- `sw.js`: service worker (hace la app instalable)
- `icon-*.png`, `favicon-32.png`: logo en todos los tamaños

## Cambiar la URL de Apps Script

Edita la constante `APPS_SCRIPT_URL` en `index.html` si vuelves a implementar y cambia la URL `/exec`.

## Requisitos en Apps Script

- `doGet` ya usa `setXFrameOptionsMode(ALLOWALL)`, necesario para mostrar la app dentro de la PWA.
- La implementación debe ser: *Ejecutar como: Yo* y *Quién tiene acceso: Cualquier persona*.
- Si cambias el código: **Implementar > Administrar implementaciones > editar (lápiz) > Nueva versión > Implementar**.

## Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `recoin-pwa`).
2. Sube estos archivos sueltos a la raíz.
3. Settings > Pages > Source: *Deploy from a branch* > Branch: `main` / `(root)` > Save.
4. Tu PWA quedará en `https://TU-USUARIO.github.io/recoin-pwa/`.

## Aviso de instalación

Al abrir la PWA en el navegador (no instalada) aparece un aviso preguntando si se desea instalar. En Android/Chrome/Edge el botón **Instalar** abre el diálogo nativo; en iOS se muestran las instrucciones de "Agregar a pantalla de inicio". No aparece si la app ya está instalada.
Para que no vuelva a salir durante unos días tras pulsar "Ahora no", cambia `INSTALL_SNOOZE_DAYS` en `index.html` (0 = siempre).

## Actualizar

Si cambias archivos de la PWA, cambia `recoin-pwa-v1` por `v2` en `sw.js` para forzar la actualización del caché.
