[**Abrir Sonexo**](https://www.sonexo.app/) · [Código revisado](https://github.com/sr3m/sonexo/tree/d5ba631d8892e4e5a6ba48ede8ce9ff44cbc1da8) · [Manual técnico](https://github.com/sr3m/sonexo/blob/d5ba631d8892e4e5a6ba48ede8ce9ff44cbc1da8/docs/README.md) · [Incidencias](https://github.com/sr3m/sonexo/issues)

Sonexo convierte una canción en un mapa de recomendaciones. Elige una portada, escucha la canción y abre la estrella para entender qué comparte con sus vecinas. También puedes empezar por un álbum, un género o un artista.

## Novedades del 16 de diciembre de 2026

### Sonexo 1.1.0 · Búsqueda y navegación

[Notas de la versión](https://github.com/sr3m/sonexo/releases/tag/v1.1.0) · [Historial](https://github.com/sr3m/sonexo/blob/main/CHANGELOG.md) · [Compilación activa](https://www.sonexo.app/version.json)

**Busca y explora.** Sonexo prepara menos fichas al escribir y reutiliza los datos musicales al elegir recomendaciones. En un ensayo local con 2.400 pistas adicionales, la búsqueda tardó un 58 % menos y calcular las lunas de 20 canciones tardó un 73 % menos. Coincidieron los resultados comparados. [Método y límites de la prueba](https://github.com/sr3m/sonexo/blob/main/docs/README.md#mediciones-de-rendimiento).

**Recorre Mi Órbita.** La galaxia reutiliza el fondo cuando el cambio es imperceptible. Abrir **Siguiente** mantiene el giro y cerrar la vista permite que el navegador libere la escena. [Cámara y memoria](https://github.com/sr3m/sonexo/wiki/Mapa).

**Escucha.** Puedes pegar un enlace de pista de Spotify en el buscador. La reproducción completa depende de la cuenta y de la autorización. En Firefox puedes usar una miniventana cuando esté disponible. [Reproducción, TV y video](https://github.com/sr3m/sonexo/wiki/Reproductor).

**YouTube en Chrome y Edge.** Activa **Más opciones → Tu música → Reproducción continua** para mantener una sola ventana visible al cambiar de pestaña y volver. Consulta [Reproducción continua, imagen en imagen y miniventana automática](https://github.com/sr3m/sonexo/wiki/Reproductor#qué-ocurre-al-pausar-o-cambiar-de-pestaña). La [actualización del reproductor](https://github.com/sr3m/sonexo/commit/d5ba631d8892e4e5a6ba48ede8ce9ff44cbc1da8) respeta la pausa manual y evita saltos si el video de la ventana no llegó a sonar.

### Playlists y segunda pantalla

**Convierte una playlist en una galaxia.** Copia el enlace de una lista pública o no listada de YouTube o YouTube Music, pégalo en **Buscar** y pulsa **Importar playlist de YouTube**. Cada grabación ocupa un planeta. Las lunas son sugerencias. Puedes escuchar la lista en orden, recorrerla por afinidad o activar Affinity Loop. La vista es temporal y admite hasta 100 videos. [Ver instrucciones y límites](https://github.com/sr3m/sonexo/wiki/Playlists).

**Lleva Sonexo a otra pantalla.** Abre [sonexo.app/tv](https://sonexo.app/tv) en el televisor y utiliza el código de diez dígitos. El mapa admite conexión directa y un respaldo cifrado. Para compartir la interfaz completa, incluidas las órbitas, consulta [Sonexo en TV](https://github.com/sr3m/sonexo/wiki/Reproductor#sonexo-en-tv).

[Detalles técnicos](https://github.com/sr3m/sonexo/blob/main/docs/README.md#de-la-playlist-a-la-galaxia) · [API y diagnóstico](https://github.com/sr3m/sonexo/wiki/API) · [Pruebas](https://github.com/sr3m/sonexo/wiki/Desarrollo)

## Encuentra tu guía

| Guía | Qué aprenderás |
|---|---|
| [Explorar el catálogo](https://github.com/sr3m/sonexo/wiki/Explorar) | Inicio, búsqueda, Top 20, Top 10 y catálogos externos |
| [Afinidad y Loop](https://github.com/sr3m/sonexo/wiki/Afinidad) | Cómo leer un porcentaje, comparar dos pistas y evitar repeticiones |
| [Mi Órbita](https://github.com/sr3m/sonexo/wiki/Mi-Orbita) | Cómo se forma tu mapa personal, qué cambia al pulsar el corazón y cómo funciona Ruta afín |
| [Cuentas y sincronización](https://github.com/sr3m/sonexo/wiki/Perfil) | Cómo conservar el acceso original al vincular Google y resolver conflictos entre equipos |
| [Reproducción y video](https://github.com/sr3m/sonexo/wiki/Reproductor) | Muestras, Apple Music, Spotify, YouTube, SoundCloud, letras y PiP |
| [Playlists y galaxias](https://github.com/sr3m/sonexo/wiki/Playlists) | Cómo crear, guardar, exportar y compartir. Qué verá quien reciba el enlace |
| [Cámara y rendimiento](https://github.com/sr3m/sonexo/wiki/Mapa) | Gestos en el móvil, temas, zoom automático y ahorro de recursos |
| [Control de versiones](https://github.com/sr3m/sonexo/wiki/Desarrollo#control-de-versiones) | Cómo se cuentan los ajustes menores, las entregas importantes y los cambios radicales |
| [Desarrollo y pruebas](https://github.com/sr3m/sonexo/wiki/Desarrollo) | Instalación, configuración, módulos y pruebas de regresión |
| [API y diagnóstico](https://github.com/sr3m/sonexo/wiki/API) | Contratos HTTP, errores y comprobaciones locales |

## Primer recorrido

1. Abre [Buscar canciones similares](https://www.sonexo.app/canciones-similares) y elige un ejemplo. Confirma artista y edición antes de escuchar.
2. Abre **Mayor afinidad** y lee los criterios disponibles. En **Comparar**, fija el mismo par y cambia el peso del tempo para ver cuánto influye.
3. Prueba **Shuffle Affinity** para renovar las propuestas alrededor de la misma pista o **Affinity Loop** para ir cambiando el centro con la música.
4. Pulsa el corazón para incorporar la canción a **Mi Órbita**. Si quieres enviar el mapa a otra persona, usa **Compartir**.

## Tres preguntas frecuentes

- **¿Por qué aparece una canción en mi primera órbita personal?** Cuentan tus acciones. En el mapa de canciones cuenta la similitud musical con la referencia.
- **¿Por qué aumenta el número de canciones de un género?** Sonexo combina el catálogo disponible con consultas externas que terminan en momentos distintos.
- **¿Qué autoriza Google?** Vincular un perfil y crear una playlist privada de YouTube son operaciones independientes.

## Alcance de esta edición

Revisión del 16 de diciembre de 2026 basada en [534c083](https://github.com/sr3m/sonexo/commit/534c0835cb661aa2c2a669e4b26d01c34022e06d). Las guías de versiones anteriores conservan las referencias originales de sus ejemplos. El índice histórico del manual técnico conserva sus propias referencias. Consulta [los cambios posteriores](https://github.com/sr3m/sonexo/compare/534c0835cb661aa2c2a669e4b26d01c34022e06d...main) si tu interfaz difiere.

**English** · [Music discovery apps](https://www.sonexo.app/en/music-discovery-apps) · [Find similar songs](https://www.sonexo.app/en/find-similar-songs) · [Similar artists](https://www.sonexo.app/en/similar-artists)