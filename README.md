# Gym App — versión instalable para Android

Aplicación web progresiva (PWA) en español. Guarda rutinas, sesiones, series, repeticiones, pesos y medidas en el almacenamiento local del navegador. Incluye temporizador, estadísticas sencillas y exportación/importación JSON.

## Importante

Esta entrega es una PWA, no un APK compilado. Para instalarla como aplicación desde Chrome en Android, debe publicarse primero en un hosting HTTPS (por ejemplo, GitHub Pages, Netlify o un servidor HTTPS propio). Después se abre la URL en Chrome y se usa **Instalar aplicación** o **Añadir a pantalla de inicio**. Tras la primera carga, el service worker conserva los archivos para uso sin conexión.

No se requiere VS Code para usarla una vez instalada. Los datos se guardan en el navegador del dispositivo. Exporta copias regularmente; borrar los datos del navegador puede eliminar los registros locales.

## Publicación rápida con GitHub Pages

1. Crea un repositorio en GitHub y sube el contenido de esta carpeta a la raíz.
2. En Settings → Pages, selecciona Deploy from a branch y la rama `main` / carpeta `/root`.
3. Espera la URL HTTPS publicada.
4. Abre esa URL desde Chrome en Android y elige Instalar aplicación.

Si se publica en una ruta de proyecto, el `start_url` y `scope` del manifest pueden requerir ajustar la ruta base al nombre del repositorio.

## Funciones incluidas

- Rutinas iniciales de cinco días, editables y ampliables.
- Creación y eliminación de rutinas.
- Registro de repeticiones, peso y finalización por serie.
- Historial de sesiones y estadísticas semanales.
- Medidas: peso, cintura, cadera, glúteos, muslos y brazos.
- Temporizador de descanso con presets de 1, 1:30, 2 y 3 minutos.
- Exportación e importación de datos JSON.
- Caché offline mediante service worker.

## Privacidad

No hay cuentas, servidor, analítica ni sincronización. Los datos permanecen en el almacenamiento local del navegador salvo que el usuario exporte un respaldo.
