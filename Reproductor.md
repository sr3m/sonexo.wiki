[Inicio](https://github.com/sr3m/sonexo/wiki/Home)  /  Reproducción y video  ·  [Abrir Sonexo](https://www.sonexo.app/)

## Elegir dónde escuchar

Selecciona la pista y pulsa ▶ en el reproductor. Si cambias de plataforma, revisa qué edición encontró antes de avanzar en la cola. Un resultado del catálogo puede carecer de audio en tu país.

| Fuente | Cómo se reproduce | Qué revisar si falla |
|---|---|---|
| iTunes | Fragmento disponible en la tienda. | Prueba otra edición si falta la muestra. |
| Apple Music | Autoriza MusicKit desde **Tu música** para escuchar dentro del mapa con suscripción compatible. | **Abrir en Apple Music** abre un destino externo. La sesión del reproductor incrustado pertenece a ese recuadro. |
| Spotify | La integración completa usa Web Playback SDK, Premium y una cuenta autorizada. | Si solo aparece el reproductor integrado, la disponibilidad y la duración dependen de ese visor. |
| YouTube | El visor carga el video elegido para el título y artista. | Abre **Otro video** para comprobar título y canal o elegir una versión distinta. |
| SoundCloud | Reproductor oficial de la pista. | Pulsa ▶ dentro del widget si se bloqueó el inicio automático. El titular y el territorio pueden limitar la escucha. |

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

[Afinidad y Loop](https://github.com/sr3m/sonexo/wiki/Afinidad) · [Playlists y galaxias](https://github.com/sr3m/sonexo/wiki/Playlists) · [Selección de videos](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/README.md#videos-de-youtube)

### Código de referencia

[floating-video.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/features/player/floating-video.js) · [picture-in-picture.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/features/player/picture-in-picture.js) · [lyric-reader.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/features/player/lyric-reader.js) · [audio-session.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/features/player/audio-session.js) · [youtube-playback.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/services/youtube-playback.js)

---

[Cuentas y sincronización](https://github.com/sr3m/sonexo/wiki/Perfil)  ←  **5 de 9**  →  [Playlists y galaxias](https://github.com/sr3m/sonexo/wiki/Playlists)