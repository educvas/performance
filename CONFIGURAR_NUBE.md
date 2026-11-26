# Sincronización en la nube

## Estado del proyecto

El proyecto Supabase ya tiene:
- Tabla `public.fpp_user_data` con `user_id`, `data` (JSONB) y `updated_at`.
- Row Level Security activada.
- Políticas SELECT, INSERT y UPDATE limitadas a `auth.uid() = user_id`.
- Tabla añadida a la publicación Realtime.
- La app usa una Publishable key pública; no utiliza `service_role` en el navegador.

## Pasos que faltan en el panel

1. Publica GitHub Pages desde `main` y `/(root)`.
2. Supabase → Authentication → URL Configuration:
   - Site URL: `https://educvas.github.io/performance/`
   - Redirect URLs: `https://educvas.github.io/performance/**`
3. Abre el sitio, Mi perfil → Sincronización en la nube, crea una cuenta e inicia sesión.

## Cómo se sincroniza

Se conserva la base IndexedDB local. Al conectarse, la aplicación lee o actualiza una fila por usuario. Los demás dispositivos con esa misma sesión reciben cambios mediante Realtime y al volver a tener la app visible.

La primera conexión pregunta qué hacer cuando detecta datos significativos tanto en local como en nube. Aceptar descarga la copia remota (exportando primero una copia local); cancelar sube el estado local y sustituye el remoto.

## Importante: conflictos

La app envía un único objeto JSON completo por usuario; no combina campos de forma granular. Evita editar la cuenta simultáneamente en dos dispositivos desconectados. Mantén exportaciones JSON periódicas, especialmente antes de restaurar o cambiar de dispositivo.
