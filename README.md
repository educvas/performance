# Football Performance Profile

Aplicación web progresiva (PWA) para registrar y analizar el rendimiento físico de un futbolista. Interfaz minimalista, formularios de evaluación adaptados a la capacidad elegida e historial de registros.

## Publicación

Este repositorio es el código público de la PWA. Publicación prevista mediante GitHub Pages desde la rama `main`, carpeta `/(root)`.

URL del sitio: **https://educvas.github.io/performance/**

En GitHub, abre **Settings → Pages** y comprueba que la fuente sea `Deploy from a branch`, rama `main`, carpeta `/(root)`.

## Sincronización entre dispositivos

La app conserva una copia local en IndexedDB y permite vincular una cuenta de Supabase:
- Mi perfil → Sincronización en la nube → crear cuenta o iniciar sesión.
- Utiliza la misma cuenta en todos tus dispositivos.
- Al iniciar sesión por primera vez, si ya hay datos en local y nube, la app pregunta qué versión conservar. Exporta una copia antes de decidir.
- Los cambios se guardan primero localmente y se envían a la nube al estar conectado. Realtime y la comprobación al volver a abrir la app ayudan a recibir cambios de otros dispositivos.
- Cada cuenta solo puede leer y modificar su propia fila en `public.fpp_user_data`, protegida por RLS.
- Conserva copias JSON independientes.

**Límite de concurrencia:** la sincronización almacena un estado JSON completo por usuario. Evita editar la misma cuenta simultáneamente en dos dispositivos sin conexión; cuando ambos vuelvan a sincronizar, una versión completa puede sustituir a la otra. Exporta copias de seguridad con regularidad.

## Privacidad y claves

- El repositorio y el código de GitHub Pages son públicos.
- Tus mediciones no se guardan en GitHub: se almacenan localmente y, al activar la cuenta, en la tabla privada por usuario de Supabase.
- El navegador utiliza únicamente una Publishable key pública. Nunca añadas una `service_role` o secret key al frontend.
- La protección de datos depende de las políticas RLS aplicadas en Supabase.
- Configura la URL del sitio en Supabase Authentication → URL Configuration:
  - Site URL: `https://educvas.github.io/performance/`
  - Redirect URL: `https://educvas.github.io/performance/**`

## Evaluaciones

Los campos cambian según la capacidad seleccionada:
- Fuerza: métricas de fuerza y carga.
- Potencia: salto, potencia, RSI y tiempos de vuelo/contacto.
- Velocidad: tiempo y distancia del sprint.
- Cambio de dirección: tiempo, lado y asimetría.
- Aeróbica: distancia, velocidad final y variables de test de campo.
- Anaeróbica/RSA: tiempos por repetición y métricas derivadas.
- Otras: resultado, unidad y protocolo.

## Funciones

- Registro de fuerza y estimación 1RM configurable (Epley, Brzycki, Lombardi).
- Importación CSV de Hevy y detección de duplicados.
- Peso y composición corporal, objetivos manuales, evolución histórica y calculadora nutricional orientativa.
- Exportación y restauración de copias JSON.
- Instalable como PWA y con caché de recursos locales.

No genera entrenamientos automáticos ni recomendaciones de coaching. Los baremos deben añadirse manualmente con su fuente documentada; no se inventan percentiles universales.
