# Football Performance Profile

Edición visual renovada: interfaz minimalista en escala de grises con acento azul, navegación reorganizada, dashboard de rendimiento y buscador de evaluaciones.

Aplicación web personal (PWA) para registrar y analizar el rendimiento físico. No utiliza servicios externos, librerías CDN ni cuentas de pago.

## Abrir la aplicación

- **Prueba rápida en PC:** abre `index.html` con un navegador moderno. El registro y los cálculos principales funcionan, pero la instalación PWA y el modo sin conexión requieren publicarla mediante HTTPS o servirla desde `localhost`.
- **Uso habitual en móvil y PC:** publica la carpeta completa en un alojamiento estático gratuito con HTTPS (por ejemplo, GitHub Pages). No necesita servidor de base de datos ni backend para esta edición.

## Instalar en el móvil o PC

1. Crea un repositorio público gratuito en GitHub y sube el contenido de esta carpeta. En GitHub Free, GitHub Pages está disponible para repositorios públicos; el sitio publicado también será público. No subas copias de seguridad ni datos deportivos al repositorio: los registros permanecen en IndexedDB de cada navegador.
2. Abre la URL publicada en Chrome, Edge o Safari.
3. En Android/Chrome: menú del navegador → **Instalar aplicación** o **Añadir a pantalla de inicio**.
4. En iPhone/iPad: Safari → **Compartir** → **Añadir a pantalla de inicio**.
5. En PC: usa el icono **Instalar** de la barra de direcciones o el menú del navegador.

## Persistencia y privacidad

- Los datos se guardan en IndexedDB dentro del navegador del dispositivo.
- No se envían a ningún servidor ni se comparten con terceros.
- Esta edición no tiene cuenta ni contraseña: quien tenga acceso al mismo perfil del navegador puede abrir la app. Evita usarla en dispositivos compartidos y protege el acceso a tu dispositivo.
- Para pasar los datos de PC a móvil (o viceversa), entra en **Mi perfil → Exportar copia** y restaura ese JSON en el otro dispositivo.
- Haz copias de seguridad periódicas. Borrar los datos del navegador puede eliminar la base local.
- La sincronización automática entre dispositivos no está incluida, porque necesitaría una base de datos remota y un sistema de autenticación.

## Hevy

La importación CSV está implementada. En Hevy: **Perfil → Ajustes → Exportar e importar datos → Exportar datos → Exportar entrenamientos**. Después, importa el CSV desde **Mi perfil**.

La API personal de Hevy requiere Hevy Pro. Esta aplicación no pide ni almacena claves API en el navegador; una integración segura directa necesitaría un backend privado, por lo que no se simula una conexión.

## Cálculos incluidos

- Estimación de 1RM configurable: Epley, Brzycki o Lombardi. Solo se usa para series de hasta 10 repeticiones; los máximos reales se guardan diferenciados.
- Fuerza relativa: 1RM / peso corporal disponible en la fecha del registro.
- RSA: mejor, peor, media, tiempo total e índice de decremento calculado como `(tiempo total / (mejor tiempo × número de sprints) − 1) × 100`.
- Velocidad media a partir de distancia y tiempo; RSI a partir del tiempo de vuelo / contacto.
- Tendencias de peso y media móvil de 7 días (según mediciones disponibles).
- Mifflin–St Jeor o Cunningham (cuando hay masa libre de grasa), gasto energético estimado y reparto de macronutrientes.

Las puntuaciones y niveles no vienen precargados: solo se muestran tras introducir un baremo propio y documentar su fuente. No se diagnostican lesiones ni se generan recomendaciones o entrenamientos.

## Contenido

- `index.html`: aplicación completa.
- `manifest.webmanifest`: metadatos de instalación.
- `sw.js`: caché offline de la aplicación.
- `icons/`: iconos de instalación.
