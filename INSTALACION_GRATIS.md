# Instalación y publicación de Football Performance Profile

## GitHub Pages

El repositorio `educvas/performance` ya contiene la versión actual de la app. Para publicarla:
1. Abre el repositorio en GitHub.
2. Entra en **Settings → Pages**.
3. En **Build and deployment**, elige **Deploy from a branch**.
4. Selecciona rama `main` y carpeta `/(root)`, y pulsa **Save**.
5. Cuando Pages termine el despliegue, abre:

   **https://educvas.github.io/performance/**

El repositorio es público y el código será visible. No subas copias JSON, mediciones ni contraseñas a GitHub.

## Configuración única de Supabase

En el panel de Supabase del proyecto `performance`, abre **Authentication → URL Configuration**:
- **Site URL:** `https://educvas.github.io/performance/`
- **Redirect URLs:** añade `https://educvas.github.io/performance/**`

La tabla `public.fpp_user_data`, RLS y las políticas por usuario ya están preparadas en el proyecto. El archivo `cloud-config.js` contiene solo la URL del proyecto y la Publishable key pública; no pegues una clave `service_role`.

## Crear cuenta y usar dos dispositivos

1. Abre la PWA publicada.
2. Entra en **Mi perfil → Sincronización en la nube**.
3. Crea una cuenta con tu correo y contraseña. Confirma el correo si Supabase te lo solicita.
4. Inicia sesión.
5. En tu segundo dispositivo, abre la misma URL e inicia sesión con la misma cuenta.

Si ambos sitios (local y nube) contienen datos, se te preguntará qué versión conservar. Exporta antes una copia JSON. La sincronización guarda un estado completo por usuario; no trabajes en paralelo sin conexión en dos dispositivos con la misma cuenta.

## Instalar

- Android/Chrome: menú ⋮ → **Instalar aplicación** o **Añadir a pantalla de inicio**.
- iPhone/Safari: **Compartir** → **Añadir a pantalla de inicio**.
- Escritorio: usa el icono **Instalar** de Chrome/Edge cuando aparezca.

## Uso local

Sin iniciar sesión, la app sigue funcionando y conserva datos en el navegador actual. La copia local no se comparte automáticamente con otro navegador; usa Exportar copia / Restaurar copia o inicia sesión para sincronizar.
