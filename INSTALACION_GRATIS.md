# Publicar e instalar Football Performance Profile gratis

La aplicación no necesita API de pago, base de datos contratada ni servidor propio. Para que el navegador permita **instalarla como PWA** en móvil y PC, necesita una URL HTTPS. Una opción gratuita es GitHub Pages.

## Publicación con GitHub Pages

1. Crea una cuenta gratuita en GitHub si aún no tienes una.
2. Crea un repositorio nuevo y selecciona **Public**. Ponle, por ejemplo, `football-performance-profile`.
3. Descomprime `football-performance-profile.zip` en el ordenador.
4. Dentro del repositorio, pulsa **Add file → Upload files** y sube los archivos y carpetas que hay dentro de la carpeta (el `index.html` debe quedar en la raíz del repositorio).
5. Pulsa **Commit changes**.
6. Abre **Settings → Pages**.
7. En **Build and deployment**, selecciona **Deploy from a branch**.
8. Elige la rama `main` y la carpeta `/(root)`, y pulsa **Save**.
9. Cuando GitHub publique el sitio, aparecerá una URL parecida a `https://TU-USUARIO.github.io/football-performance-profile/`.
10. Abre esa dirección en el móvil y en el PC.

**Importante sobre privacidad:** con GitHub Free el repositorio debe ser público para usar Pages. El código publicado será visible para cualquiera, pero la aplicación no sube tus mediciones ni las guarda en GitHub: cada navegador guarda sus propios datos localmente. No subas nunca un archivo JSON de copia de seguridad al repositorio.

## Instalar

- **Android:** abre la URL en Chrome → menú ⋮ → *Instalar aplicación* o *Añadir a pantalla de inicio*.
- **iPhone:** abre la URL en Safari → *Compartir* → *Añadir a pantalla de inicio*.
- **Windows / macOS:** abre la URL en Chrome o Edge → icono *Instalar* de la barra de direcciones o menú del navegador.

## Mover el expediente entre dispositivos

1. En el dispositivo de origen: **Mi perfil → Exportar copia**.
2. Pasa el archivo `.json` al otro dispositivo mediante un medio privado.
3. En el dispositivo de destino: **Mi perfil → Restaurar copia** y elige el JSON.

La restauración sustituye los datos locales de ese navegador. Guarda una copia antes de restaurar.
