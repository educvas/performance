# Actualizar Football Performance Profile

Los cambios actuales ya están publicados en la rama `main` del repositorio `educvas/performance`. No hace falta volver a subir el ZIP para esta versión.

Para futuras versiones:
1. Haz una copia JSON desde **Mi perfil → Exportar copia**.
2. Sube los archivos nuevos a la raíz del repositorio, sustituyendo los anteriores.
3. Conserva `cloud-config.js`, `manifest.webmanifest`, `sw.js` y la carpeta `icons/`.
4. No subas copias JSON ni datos deportivos al repositorio público.
5. Cada versión debe cambiar el nombre `CACHE_NAME` de `sw.js` para forzar la renovación de la caché.

Después del commit, GitHub Pages publicará la nueva versión si está configurado desde `main` y `/(root)`.
