[Inicio](https://github.com/sr3m/sonexo/wiki/Home)  /  Cámara y rendimiento  ·  [Abrir Sonexo](https://www.sonexo.app/)

## Explorar una galaxia de playlist

El sol **Playlist** identifica una lista temporal. Cada planeta es una grabación. **Descubrir** o el zoom hacia afuera permiten explorar otras zonas del mapa. Al acercarte puedes examinar las lunas. La aplicación calcula sistemas en torno a los planetas visibles para limitar el trabajo y conserva las lunas ya dibujadas al ampliar el catálogo. Si una canción no tiene suficientes datos o el filtro de idioma descarta sus vecinas, puede aparecer sin satélites.

En una TV vinculada, el mapa de escritorio representa la canción o el álbum seleccionado. Para ver toda la vista orbital, utiliza [la captura de pestaña o la duplicación del sistema](https://github.com/sr3m/sonexo/wiki/Reproductor#sonexo-en-tv).

## Moverse por el mapa

La primera visita usa **3D** y **Girar**. Desactiva el giro para arrastrar la cámara. Puedes pasar a 2D y volver a 3D conservando la preferencia de arrastre. En el teléfono abre **Más → Vista** para recuperar controles que no caben en la cabecera.

| Acción | Resultado esperado |
|---|---|
| Tocar una canción vecina y volver a tocarla | Primero aparece la ficha. Después cambia el centro conservando la escala. |
| Arrastrar con un dedo | Gira en 3D con Girar activo. En desplazamiento mueve el encuadre. El umbral de arrastre es 6 px. |
| Pellizcar con dos dedos | La distancia controla la escala y el punto medio mueve la cámara. La rotación filtra cambios angulares pequeños, con una zona muerta de 0,12 radianes. |
| Abrir otra rama y retroceder | El historial recupera la vista guardada de cada paso. Las flechas aparecen al navegar. |
| Pulsar Volver al centro | Restablece el encuadre. En Mi Órbita también puedes tocar el sol. |

Las líneas más intensas parten del centro. Las secundarias muestran relaciones entre ramas. El dorado destaca la mejor afinidad. En **Ajustar afinidad → Portadas** puedes cambiar las portadas circulares por cuadradas con esquinas redondeadas. **Clásico** usa rojo o verde al activar Spotify. **Neón** usa cian y violeta. Estos ajustes conservan la música y los pesos.

## Teléfono y pantalla de inicio

La barra inferior reúne Álbumes, Canciones, Géneros y Artistas. La lupa tiene su propio botón. El buscador ajusta su altura al teclado. En iPhone, abre Sonexo en Safari y usa **Compartir → Añadir a pantalla de inicio**. Comprueba el espacio inferior tanto en Safari como al abrir el icono.

El video empieza en el espacio de la portada. Al ampliarlo en vertical ocupa una fila sobre el reproductor y en horizontal puede ocupar una columna lateral. Al minimizarlo, comprueba que siga accesible la pista activa. En pantallas grandes puedes mover la ventana separada. Consulta [Reproducción y video](https://github.com/sr3m/sonexo/wiki/Reproductor) para cambiar la presentación sin perder la posición.

## Movimiento durante una canción

Con el movimiento habilitado, la animación puede comenzar tras cinco segundos sin interacción. Si se conoce la duración, el progreso p es el tiempo reproducido dividido por la duración, limitado al intervalo [0, 1]. El factor de expansión sigue la curva **(1 − cos(2πp)) / 2**.

| Progreso | 0 % | 25 % | 50 % | 75 % | 100 % |
|---|---:|---:|---:|---:|---:|
| Factor de expansión | 0 | 0,5 | 1 | 0,5 | 0 |

La cámara se aleja gradualmente hasta la mitad y vuelve al final. El factor mide la fase del movimiento, no el porcentaje de zoom mostrado. El tempo ajusta la rapidez orbital entre 0,90 y 1,10 veces la base. Sin duración válida no se calcula la fase. Los gestos permiten retomar el control manual.

## Cómo se reduce el trabajo de dibujo

- Los eventos de cámara se agrupan con requestAnimationFrame. El desplazamiento puro reutiliza curvas. Durante un pellizco rápido compatible se transforma el grupo y al finalizar se calcula la proyección definitiva.
- Los haces reutilizan hasta seis elementos en escritorio, cuatro en móvil y tres en equipos limitados o mapas densos. La proyección mantiene portadas y enlaces en el mismo sistema de coordenadas.
- En móvil se intenta actualizar las órbitas unas 30 veces por segundo. El zoom automático en 3D se evalúa cada 100 ms de animación. Son objetivos adaptativos. La carga, el ahorro de datos y los retrasos pueden reducir la frecuencia y simplificar filtros.
- Al ocultar la pestaña se suspende la animación. La reproducción tiene sus propias reglas según la plataforma. Si hay calentamiento, compara el mismo mapa con movimiento reducido y sin video antes de atribuirlo a una sola causa.

**Prueba visual.** Repite una pista en vertical y horizontal, abre la letra, amplía el video y vuelve a la barra. Comprueba que el centro quede visible, que los enlaces sigan a las portadas y que un pellizco no abra una canción accidentalmente.

### Código de referencia

[idle-orbit.js](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/src/features/motion/idle-orbit.js) · [motion.js](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/src/features/motion/motion.js) · [explore3d.js](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/src/features/explore3d/explore3d.js) · [header.css](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/src/styles/header.css)

---

[Playlists y galaxias](https://github.com/sr3m/sonexo/wiki/Playlists)  ←  **7 de 9**  →  [Desarrollo y pruebas](https://github.com/sr3m/sonexo/wiki/Desarrollo)