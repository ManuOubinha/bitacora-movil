# Bitácora móvil

App web muy sencilla para apuntar en el barco, sin cobertura, la pesca del día (especies, arte y kilos) y pasarla con un
archivo `.json` a la Bitácora del ordenador (Pesca → «📲 Importar del móvil»).

- Los datos se guardan **solo en el móvil** (localStorage del navegador). Esta página no lleva datos ni envía nada a ningún servidor.
- Para instalarla: abrir la página en Chrome (Android) → menú ⋮ → «Añadir a pantalla de inicio» / «Instalar aplicación».
- Al cambiar algo, subir `VERSION` en `sw.js` para que el móvil descargue la versión nueva.
