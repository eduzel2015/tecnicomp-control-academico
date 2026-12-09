TECNICOMP CONTROL ACADÉMICO — PWA LOCAL
========================================

CONTENIDO
- index.html: interfaz principal.
- app.js: funciones y base de datos IndexedDB.
- styles.css: diseño adaptable a teléfonos.
- manifest.webmanifest: configuración de instalación PWA.
- sw.js: caché para funcionamiento sin conexión.
- icon.svg: icono de la aplicación.

IMPORTANTE: una PWA necesita servirse desde HTTPS (o localhost para pruebas).
No se instala abriendo el archivo index.html directamente.

PUBLICACIÓN
1. Sube todos los archivos de esta carpeta a un alojamiento web estático con HTTPS.
2. Abre la dirección HTTPS en Chrome en Android.
3. Espera a que cargue una vez con Internet.
4. En el menú de Chrome elige "Instalar aplicación" o "Agregar a pantalla de inicio".
5. Abre TECNICOMP desde su icono. Tras la primera carga, el caché permite abrir la app sin conexión.

DATOS Y SEGURIDAD
- Los datos se guardan localmente en IndexedDB de ese navegador/dispositivo.
- No hay sincronización entre dispositivos ni servidor.
- No borres los datos del sitio/navegador sin exportar primero una copia.
- Usa la sección "Copias" para exportar e importar JSON.
- El respaldo puede contener datos personales de alumnos; consérvalo de forma privada.

ALCANCE DE ESTA VERSIÓN INICIAL
Incluye carreras, módulos, alumnos, evaluaciones, notas, un reporte individual imprimible
y copias de seguridad. Es una base funcional inicial; faltan autenticación, edición avanzada,
asistencia, horarios completos, registro general por módulo y PDF automatizado.
