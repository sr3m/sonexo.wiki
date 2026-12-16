[Inicio](https://github.com/sr3m/sonexo/wiki/Home)  /  Desarrollo y pruebas  ·  [Abrir Sonexo](https://www.sonexo.app/)

## Cambios del 16 de diciembre de 2026

- **Importación.** [search.js](https://github.com/sr3m/sonexo/blob/main/src/features/search/search.js) valida el enlace, extrae el ID y descarta respuestas atrasadas. [youtube.js](https://github.com/sr3m/sonexo/blob/main/api/youtube.js) consulta YouTube Data API o los respaldos públicos. La clave del servidor es opcional. El cliente OAuth para exportar cumple otra función.
- **Galaxia.** [orbit.js](https://github.com/sr3m/sonexo/blob/main/src/features/account/orbit.js) separa la colección temporal del perfil. [El motor orbital](https://github.com/sr3m/sonexo/blob/main/src/core/orbit.js) excluye las pistas centrales de sus recomendaciones. [orbit-catalog.js](https://github.com/sr3m/sonexo/blob/main/src/features/account/orbit-catalog.js) usa las coincidencias de artista y título para enriquecer el género.
- **Reproducción.** El video importado se asocia a una copia de la pista. Una selección manual conserva la prioridad. Si se recarga la página, se omite la restauración de la colección temporal.
- **Segunda pantalla.** El receptor de escritorio usa el mapa validado, un canal WebRTC directo o el último estado cifrado. La captura de la pestaña exige una acción del usuario. [Arquitectura y límites](https://github.com/sr3m/sonexo/blob/main/docs/README.md#segunda-pantalla).

### Pruebas de regresión

    node --test tests/playlist-import.test.mjs tests/youtube-resolver.test.mjs
    node --test tests/music-search.test.mjs tests/orbit*.test.mjs tests/tv-*.test.mjs

Prueba también la importación en el navegador. Comprueba el orden de los títulos, la diferencia entre pistas y lunas, la indicación de lista parcial, el regreso desde Explorar y el cierre sin añadir favoritos. Cambia el texto de búsqueda antes de que termine una lectura para confirmar que se descarta el resultado anterior. Para TV, verifica por separado mapa directo, modo de compatibilidad y captura de pestaña.

## Instalar y ejecutar

Usa Node.js 26 y npm, según la configuración del proyecto. Ejecuta los comandos desde la raíz del repositorio.

```bash
git clone https://github.com/sr3m/sonexo.git
cd sonexo
npm ci
npm run dev
```

Abre [127.0.0.1:3000](http://127.0.0.1:3000/). El servidor de desarrollo vuelve a leer el cliente al recargar. Reinicia el proceso si modificas el servidor o la compilación. Las cuentas de prueba y los enlaces locales en memoria duran hasta el reinicio. El catálogo incluido permite evaluar el mapa y el comparador. Las fuentes externas y el audio requieren conexión.

En otra terminal, dentro del proyecto, ejecuta **npm test** para lanzar las pruebas de Node y **npm run build** para generar la salida. Detén el servidor de desarrollo antes de ejecutar **npm start** en el mismo puerto.

## Recorrido por el código

| Cambio deseado | Dónde empezar | Qué verificar después |
|---|---|---|
| Incorporar una fuente | [Catálogo](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/src/services/catalog.js) y [Directorios](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/server/genre-catalog.js) | Identificadores, edición, campos opcionales y respuestas parciales. |
| Cambiar recomendaciones | [Afinidad](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/src/core/affinity.js) y [Versiones](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/src/core/versions.js) | Comparador, primera capa, estrella, mezcla y Loop. |
| Modificar una vista | [Mapa](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/src/features/map/network.js) y [Animación](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/src/features/motion/motion.js) | Enlaces durante el giro, historial y gestos táctiles. |
| Cambiar de pista | [Sesión](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/src/features/player/affinity-loop.js) y [Audio](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/src/features/player/audio-session.js) | Candidata pendiente, reproducción confirmada y recuperación de fallos. |
| Ajustar datos personales | [Órbita](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/src/core/orbit.js) y [Persistencia](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/server/profiles.js) | Reintentos, versiones concurrentes y separación entre perfiles. |

[La compilación](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/build.mjs) reúne módulos y estilos en orden explícito. Cuando agregues un archivo, revisa que forme parte del paquete generado. [La entrada del cliente](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/src/main.js) inicia la interfaz. [El servidor local](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/server.mjs) comparte manejadores con las funciones de producción. Vercel ejecuta npm run build, sirve **dist** y dirige las rutas de galaxias a la portada. La política de caché de un día para recursos versionados se aplica a /assets con el parámetro v de doce dígitos hexadecimales.

## Configurar servicios opcionales

| Función | Variables y comprobación |
|---|---|
| Perfiles y galaxias | BLOB_READ_WRITE_TOKEN para el almacén privado. SONEXO_BLOB_READER identifica lecturas internas donde se requiere. Mantén ambos valores independientes y en el servidor. |
| Acceso con Google | SONEXO_GOOGLE_CLIENT_ID y orígenes web autorizados. Con SONEXO_GOOGLE_CLIENT_SECRET se usa código y PKCE. Registra el retorno HTTPS en /api/auth para cada dominio del flujo. |
| Acceso con Apple | SONEXO_APPLE_SERVICE_ID, SONEXO_APPLE_TEAM_ID, SONEXO_APPLE_KEY_ID y SONEXO_APPLE_PRIVATE_KEY. Comprueba dominio y retorno. |
| Apple Music | SONEXO_MUSICKIT_TEAM_ID, SONEXO_MUSICKIT_KEY_ID, SONEXO_MUSICKIT_PRIVATE_KEY y SONEXO_MUSICKIT_ORIGINS para la firma. La opción de token web fijo SONEXO_MUSICKIT_WEB_TOKEN se expone al cliente. |
| Spotify | SONEXO_SPOTIFY_CLIENT_ID. Verifica el retorno registrado y la cuenta autorizada. La escritura de listas se pide aparte. |
| YouTube | SONEXO_YOUTUBE_API_KEY para consultas del servidor. SONEXO_YOUTUBE_CLIENT_ID para autorizar la exportación privada con YouTube Data API v3. |

Mantén secretos y claves privadas fuera del código, del paquete público y de las capturas de incidencias. Tras cambiar identificadores incorporados al cliente, recompila y comprueba el origen de la instalación. [Configuración detallada de proveedores](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/README.md#configuración-del-proyecto).

## Control de versiones

La primera entrega etiquetada es [v1.1.0](https://github.com/sr3m/sonexo/releases/tag/v1.1.0). El [historial de cambios](https://github.com/sr3m/sonexo/blob/main/CHANGELOG.md) guarda las versiones y el apartado **Pendientes de numerar**. Ejecuta `npm run cambio` para ver los contadores locales. [La compilación activa](https://www.sonexo.app/version.json) muestra el número, el commit desplegado y los pendientes de producción.

| Alcance | Cómo registrarlo | Cuándo cambia el número |
| --- | --- | --- |
| Ajuste o corrección menor | `npm run cambio -- menor "Descripción"` | Al completar diez, 1.1.0 pasa a 1.1.1. |
| Mejora importante | `npm run cambio -- importante "Descripción"` | Se acumula para la próxima entrega importante. |
| Conjunto de mejoras importantes | `npm run cambio -- grupo` | Al cerrar el grupo, 1.1.3 pasa a 1.2.0. Se conservan los ajustes pendientes de la próxima decena. |
| Transformación radical | `npm run cambio -- radical "Descripción"` | 1.2.4 pasa a 2.0.0. Comienza una serie nueva y se cierran todos los pendientes. |

Una mejora cuenta una vez aunque requiera varios commits. Las pruebas y la documentación de ese cambio forman parte de la misma entrada. La primera y la última fila hacen el salto automáticamente al cumplir su condición. El equipo decide cuándo cerrar un conjunto importante.

Al preparar la publicación, revisa los dos README y las páginas afectadas de esta wiki. Comprueba la salida de `npm test` y `npm run build`. Si cambia el número, etiqueta el commit que coincide con [producción](https://www.sonexo.app/version.json) y vincula sus notas a la portada. Conserva las etiquetas anteriores.

[Procedimiento completo](https://github.com/sr3m/sonexo/blob/main/docs/README.md#control-de-versiones) · [Pruebas de numeración](https://github.com/sr3m/sonexo/blob/main/tests/versioning.test.mjs) · [Mediciones de rendimiento](https://github.com/sr3m/sonexo/blob/main/docs/README.md#mediciones-de-rendimiento)

## Antes de publicar un cambio

1. Ejecuta pruebas y compilación. Comprueba el inicio sin sesión, ambas traducciones, el icono de pantalla de inicio y las guías públicas en español e inglés. Revisa el sitemap generado y los enlaces de ejemplo.
2. Compara un par con un dato ausente y otro con similitud cero. Cambia de género antes de recibir la respuesta y comprueba que el resultado tardío no desplace el centro.
3. Prueba una muestra, una transición, una pista indisponible y el retorno desde una pestaña oculta. Repite en teléfono con el teclado y el video abiertos.
4. Usa perfiles de prueba para comprobar vinculación, escrituras concurrentes y reapertura de una galaxia sin sesión. No incluyas credenciales ni enlaces privados en los informes.
5. Para revisar mediciones, ten en cuenta que Web Analytics y Speed Insights se limitan a la portada HTTPS de producción. Se excluyen el desarrollo, las vistas previas y los enlaces con parámetros, fragmentos o galaxias. También se consultan las preferencias de privacidad GPC y DNT.

[API y diagnóstico](https://github.com/sr3m/sonexo/wiki/API) · [Scripts y dependencias](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/package.json) · [Configuración de Vercel](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/vercel.json) · [Índice técnico histórico](https://github.com/sr3m/sonexo/blob/534c0835cb661aa2c2a669e4b26d01c34022e06d/docs/README.md)

---

[Cámara y rendimiento](https://github.com/sr3m/sonexo/wiki/Mapa)  ←  **8 de 9**  →  [API y diagnóstico](https://github.com/sr3m/sonexo/wiki/API)