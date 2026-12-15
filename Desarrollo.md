[Inicio](https://github.com/sr3m/sonexo/wiki/Home)  /  Desarrollo y pruebas  ·  [Abrir Sonexo](https://www.sonexo.app/)

## Instalar y ejecutar

Necesitas Node.js 20.1 o posterior y npm. Ejecuta los comandos desde la raíz del repositorio.

```bash
git clone https://github.com/sr3m/sonexo.git
cd sonexo
npm install
npm run dev
```

Abre [127.0.0.1:3000](http://127.0.0.1:3000/). El servidor de desarrollo vuelve a leer el cliente al recargar. Reinicia el proceso si modificas el servidor o la compilación. Las cuentas de prueba y los enlaces locales en memoria duran hasta el reinicio. El catálogo incluido permite evaluar el mapa y el comparador. Las fuentes externas y el audio requieren conexión.

En otra terminal, dentro del proyecto, ejecuta **npm test** para lanzar las pruebas de Node y **npm run build** para generar la salida. Detén el servidor de desarrollo antes de ejecutar **npm start** en el mismo puerto.

## Recorrido por el código

| Cambio deseado | Dónde empezar | Qué verificar después |
|---|---|---|
| Incorporar una fuente | [Catálogo](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/services/catalog.js) y [Directorios](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/server/genre-catalog.js) | Identificadores, edición, campos opcionales y respuestas parciales. |
| Cambiar recomendaciones | [Afinidad](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/core/affinity.js) y [Versiones](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/core/versions.js) | Comparador, primera capa, estrella, mezcla y Loop. |
| Modificar una vista | [Mapa](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/features/map/network.js) y [Animación](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/features/motion/motion.js) | Enlaces durante el giro, historial y gestos táctiles. |
| Cambiar de pista | [Sesión](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/features/player/affinity-loop.js) y [Audio](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/features/player/audio-session.js) | Candidata pendiente, reproducción confirmada y recuperación de fallos. |
| Ajustar datos personales | [Órbita](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/core/orbit.js) y [Persistencia](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/server/profiles.js) | Reintentos, versiones concurrentes y separación entre perfiles. |

[La compilación](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/build.mjs) reúne módulos y estilos en orden explícito. Cuando agregues un archivo, revisa que forme parte del paquete generado. [La entrada del cliente](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/main.js) inicia la interfaz. [El servidor local](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/server.mjs) comparte manejadores con las funciones de producción. Vercel ejecuta npm run build, sirve **dist** y dirige las rutas de galaxias a la portada. La política de caché de un día para recursos versionados se aplica a /assets con el parámetro v de doce dígitos hexadecimales.

## Configurar servicios opcionales

| Función | Variables y comprobación |
|---|---|
| Perfiles y galaxias | BLOB_READ_WRITE_TOKEN para el almacén privado. SONEXO_BLOB_READER identifica lecturas internas donde se requiere. Mantén ambos valores independientes y en el servidor. |
| Acceso con Google | SONEXO_GOOGLE_CLIENT_ID y orígenes web autorizados. Con SONEXO_GOOGLE_CLIENT_SECRET se usa código y PKCE. Registra el retorno HTTPS en /api/auth para cada dominio del flujo. |
| Acceso con Apple | SONEXO_APPLE_SERVICE_ID, SONEXO_APPLE_TEAM_ID, SONEXO_APPLE_KEY_ID y SONEXO_APPLE_PRIVATE_KEY. Comprueba dominio y retorno. |
| Apple Music | SONEXO_MUSICKIT_TEAM_ID, SONEXO_MUSICKIT_KEY_ID, SONEXO_MUSICKIT_PRIVATE_KEY y SONEXO_MUSICKIT_ORIGINS para la firma. La opción de token web fijo SONEXO_MUSICKIT_WEB_TOKEN se expone al cliente. |
| Spotify | SONEXO_SPOTIFY_CLIENT_ID. Verifica el retorno registrado y la cuenta autorizada. La escritura de listas se pide aparte. |
| YouTube | SONEXO_YOUTUBE_API_KEY para consultas del servidor. SONEXO_YOUTUBE_CLIENT_ID para autorizar la exportación privada con YouTube Data API v3. |

Mantén secretos y claves privadas fuera del código, del paquete público y de las capturas de incidencias. Tras cambiar identificadores incorporados al cliente, recompila y comprueba el origen de la instalación. [Configuración detallada de proveedores](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/README.md#configuración-del-proyecto).

## Antes de publicar un cambio

1. Ejecuta pruebas y compilación. Comprueba el inicio sin sesión, ambas traducciones, el icono de pantalla de inicio y las guías públicas en español e inglés. Revisa el sitemap generado y los enlaces de ejemplo.
2. Compara un par con un dato ausente y otro con similitud cero. Cambia de género antes de recibir la respuesta y comprueba que el resultado tardío no desplace el centro.
3. Prueba una muestra, una transición, una pista indisponible y el retorno desde una pestaña oculta. Repite en teléfono con el teclado y el video abiertos.
4. Usa perfiles de prueba para comprobar vinculación, escrituras concurrentes y reapertura de una galaxia sin sesión. No incluyas credenciales ni enlaces privados en los informes.
5. Para revisar mediciones, ten en cuenta que Web Analytics y Speed Insights se limitan a la portada HTTPS de producción. Se excluyen el desarrollo, las vistas previas y los enlaces con parámetros, fragmentos o galaxias. También se consultan las preferencias de privacidad GPC y DNT.

[API y diagnóstico](https://github.com/sr3m/sonexo/wiki/API) · [Scripts y dependencias](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/package.json) · [Configuración de Vercel](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/vercel.json) · [Índice técnico histórico](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/docs/README.md)

---

[Cámara y rendimiento](https://github.com/sr3m/sonexo/wiki/Mapa)  ←  **8 de 9**  →  [API y diagnóstico](https://github.com/sr3m/sonexo/wiki/API)