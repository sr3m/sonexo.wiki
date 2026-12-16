[Inicio](https://github.com/sr3m/sonexo/wiki/Home)  /  Reproducción y video  ·  [Abrir Sonexo](https://www.sonexo.app/)

## Escuchar una playlist importada

La lista tiene una cola propia. **En orden** conserva la primera aparición de cada grabación. **Ruta de afinidad** recorre las canciones en un orden distinto y **Affinity Loop** permite salir hacia sus recomendaciones. Al elegir YouTube, se respeta primero un enlace que hayas asignado manualmente. Después se prioriza el ID del video de la lista. Si el propietario restringe la reproducción integrada, revisa **Otro video**.

## Sonexo en TV

1. Entra a [sonexo.app/tv](https://sonexo.app/tv) en el navegador de la TV. Conecta ambos equipos a la misma red Wi-Fi.
2. Abre **Sonexo en TV** en el dispositivo que controla la música, escribe los diez dígitos y pulsa **Vincular TV**.
3. Para mostrar el mapa de una canción o álbum, basta con vincular. La TV reproduce el diseño de escritorio y el progreso. El modo de compatibilidad actualiza el mapa cada pocos segundos por un canal cifrado.
4. Para mostrar la galaxia de una playlist, Mi Órbita o toda la interfaz, utiliza **Mostrar la pestaña completa** si el enlace directo y el navegador lo permiten. Selecciona la pestaña actual. Para transmitir sonido marca **Incluir audio de la pestaña** y habilita el audio en la TV.
5. Usa **Volver al mapa de TV** para detener la captura o **Desconectar TV** para cerrar la sesión.

El modo de compatibilidad solo transporta el estado del mapa. Si la TV carece de navegador o la captura no está disponible, usa la duplicación de pantalla del sistema con un receptor compatible. [Detalles técnicos](https://github.com/sr3m/sonexo/blob/main/docs/README.md#segunda-pantalla).

## Elegir dónde escuchar

Selecciona la pista y pulsa ▶ en el reproductor. Si cambias de plataforma, revisa qué edición encontró antes de avanzar en la cola. Un resultado del catálogo puede carecer de audio en tu país.

| Fuente | Cómo se reproduce | Qué revisar si falla |
|---|---|---|
| iTunes | Fragmento disponible en la tienda. | Prueba otra edición si falta la muestra. |
| Apple Music | Autoriza MusicKit desde **Tu música** para escuchar dentro del mapa con suscripción compatible. | **Abrir en Apple Music** abre un destino externo. La sesión del reproductor incrustado pertenece a ese recuadro. |
| Spotify | La integración completa usa Web Playback SDK, Premium y una cuenta autorizada. | Si solo aparece el reproductor integrado, la disponibilidad y la duración dependen de ese visor. |
| YouTube | El visor carga el video elegido para el título y artista. | Abre **Otro video** para comprobar título y canal o elegir una versión distinta. |
| SoundCloud | Reproductor oficial de la pista. | Pulsa ▶ dentro del widget si se bloqueó el inicio automático. El titular y el territorio pueden limitar la escucha. |

### Qué ocurre al pausar o cambiar de pestaña

- **Spotify.** La [Web API y el SDK](https://github.com/sr3m/sonexo/blob/9c2d868df1ca43be700e64600ec4fbf0b1baab17/src/services/spotify-playback.js) permiten iniciar y controlar la reproducción con una cuenta compatible. El [visor oficial](https://github.com/sr3m/sonexo/blob/9c2d868df1ca43be700e64600ec4fbf0b1baab17/src/services/spotify-embed.js) tiene sus propias condiciones. Al pausar el SDK, Sonexo detiene el temporizador de progreso y sigue aceptando los cambios de posición que comunica Spotify. Al reanudar, vuelve a usar un único reloj.
- **Reproducción continua en Chrome y Edge.** Abre **Más opciones → Tu música → Reproducción continua** en el escritorio. Si ya escuchas YouTube, la ventana se abre al activar la opción. Si está en pausa, pulsa **Play** en Sonexo. Deja la ventana visible. Al cambiar de pestaña y volver, Sonexo conserva el mismo video en marcha. Para devolverlo a la página, pulsa **Volver al reproductor** o cierra la ventana. Sonexo respeta las pausas manuales.
- **PiP al salir.** Con el video acoplado o separado, Sonexo intenta abrir **Imagen en imagen** cuando sales de la pestaña. Si el video arranca, Sonexo conserva la ventana mientras el navegador lo permita. [Chrome limita el inicio automático](https://developer.chrome.com/blog/automatic-picture-in-picture-media-playback) para videos incrustados. Si el navegador pide un gesto, activa la opción anterior o pulsa **Seguir al minimizar** mientras suena la música.
- **Si la ventana se queda en 0:00.** Cuando el visor responde pero YouTube sigue cargando durante 14 segundos, Sonexo cierra esa ventana y recupera el reproductor de la página al estar visible. Si el video nunca llegó a sonar en PiP, conserva el punto de pausa y el volumen originales.
- **Miniventana automática.** En Chrome y Edge de escritorio, abre **Tu música**, activa esta opción y permite las ventanas emergentes para Sonexo. Si PiP falla, Sonexo intentará abrir una ventana normal. Puede quedar detrás de otras ventanas. Para tener el video siempre encima, pulsa **Seguir al minimizar** antes de salir. Una pausa manual se conserva. Si el navegador bloquea el audio, Sonexo intenta recuperarlo al volver al reproductor visible. [Detalle del cambio](https://github.com/sr3m/sonexo/commit/d5ba631d8892e4e5a6ba48ede8ce9ff44cbc1da8).
- [Guía del traspaso y sus límites](https://github.com/sr3m/sonexo/blob/main/docs/README.md#youtube-al-cambiar-de-pestaña) · [Historial de cambios](https://github.com/sr3m/sonexo/blob/main/CHANGELOG.md).
- **YouTube y Firefox.** Con el video en marcha, usa **Imagen en imagen**. Si el navegador ofrece **Abrir miniventana**, puedes mantener el visor visible al cambiar de pestaña. El navegador y el proveedor deciden si se puede abrir o reanudar automáticamente. [Controles de video](https://github.com/sr3m/sonexo/blob/d5ba631d8892e4e5a6ba48ede8ce9ff44cbc1da8/src/services/youtube-playback.js).
- **TV.** Cuando duplicas la pestaña completa, el dispositivo deja de enviar por separado la posición de la cámara. También suspende esos mensajes si ocultas la página. Al regresar al mapa visible se reanuda la sincronización mientras la vinculación siga activa. [Sesión de TV](https://github.com/sr3m/sonexo/blob/f19cef6bfae5fdb5062761c5c927e2ca8b35331a/src/features/map/tv-session.js).

### Video, portada y letras

En escritorio, el video acoplado ocupa el lado izquierdo de la barra. **Separar video** permite mover la ventana con el asa. **Acoplar al reproductor** recupera la barra usando el mismo visor. En móvil el espacio disponible condiciona la presentación. Distingue la portada de una pista seleccionada del video ya iniciado.

Abre **Letra** para consultar el texto disponible. Puedes ajustar la ventana de lectura y combinarla con el video. Si la versión en vivo no coincide, comprueba el título y el álbum. Una pista instrumental, una búsqueda sin coincidencias y un proveedor temporalmente inaccesible son casos distintos.

La barra controla la salida activa cuando el proveedor y el navegador lo permiten. Si mover el volumen no altera el sonido en el teléfono, prueba los botones físicos. Si el navegador bloquea el inicio automático, toca el visor directamente.

## YouTube en iPhone y iPad

1. Inicia el video y abre **Imagen en imagen → Abrir a pantalla completa**. El visor puede recargarse desde el segundo actual y pedir otro toque en ▶.
2. Usa el control de PiP del sistema si aparece. Su disponibilidad depende del navegador, el video y la cuenta. Cambiar de pestaña por sí solo no garantiza PiP. El visor integrado puede pausarse al salir e intentar reanudar al volver.
3. Si falta el control, usa **Continuar en YouTube** para abrir la pista en su posición. La reproducción de música en segundo plano depende del servicio y del plan del oyente.
4. Para regresar, cierra la pantalla completa y elige **Imagen en imagen → Volver al video integrado**.

## Transiciones de Affinity Loop

Con muestras compatibles y ahorro de datos desactivado, Sonexo prepara la próxima pista a seis segundos del final. En los últimos tres segundos cruza las dos salidas con curvas de potencia constante. La anterior espera a que arranque la siguiente. Al pausar o buscar otra posición, el movimiento de la portada sigue el tiempo de reproducción.

Cuando el dispositivo limita el volumen programable o impide dos salidas simultáneas, se reutiliza una salida y puede oírse una pausa. Con Apple Music, Spotify y YouTube los cambios son secuenciales. Si falla una opción, el bucle puede probar otra candidata.

[Afinidad y Loop](https://github.com/sr3m/sonexo/wiki/Afinidad) · [Playlists y galaxias](https://github.com/sr3m/sonexo/wiki/Playlists) · [Selección de videos](https://github.com/sr3m/sonexo/blob/9c2d868df1ca43be700e64600ec4fbf0b1baab17/README.md#videos-de-youtube)

### Código de referencia

[floating-video.js](https://github.com/sr3m/sonexo/blob/9c2d868df1ca43be700e64600ec4fbf0b1baab17/src/features/player/floating-video.js) · [picture-in-picture.js](https://github.com/sr3m/sonexo/blob/d5ba631d8892e4e5a6ba48ede8ce9ff44cbc1da8/src/features/player/picture-in-picture.js) · [lyric-reader.js](https://github.com/sr3m/sonexo/blob/9c2d868df1ca43be700e64600ec4fbf0b1baab17/src/features/player/lyric-reader.js) · [audio-session.js](https://github.com/sr3m/sonexo/blob/9c2d868df1ca43be700e64600ec4fbf0b1baab17/src/features/player/audio-session.js) · [youtube-playback.js](https://github.com/sr3m/sonexo/blob/d5ba631d8892e4e5a6ba48ede8ce9ff44cbc1da8/src/services/youtube-playback.js)

---

[Cuentas y sincronización](https://github.com/sr3m/sonexo/wiki/Perfil)  ←  **5 de 9**  →  [Playlists y galaxias](https://github.com/sr3m/sonexo/wiki/Playlists)