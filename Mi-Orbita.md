[Inicio](https://github.com/sr3m/sonexo/wiki/Home)  /  Mi Órbita  ·  [Abrir Sonexo](https://www.sonexo.app/)

## ¿De quién es la órbita?

En **My Orbit (Mi Órbita)**, tú eres el Sol. Cada planeta tiene su propia órbita a tu alrededor. La que da nombre a esta vista es la tuya, la trayectoria que recorres con todo tu sistema por el universo musical de Sonexo.

Imagina que exploras una galaxia y encuentras una canción que quieres volver a escuchar. Al guardarla, la atraes a tu sistema como un **planeta**. A su alrededor pueden aparecer **lunas**, canciones que comparten rasgos musicales con ella. Si una de esas lunas te encanta y la guardas, se convierte en un planeta que te acompaña en el viaje.

Esa es la idea de la **gravedad musical**. Las canciones que más escuchas pueden acercarse al Sol. Con el tiempo, tu sistema refleja cómo cambian tus gustos, incluso cuando vuelves a una canción que habías dejado atrás.

> *Tu gravedad. Tu trayectoria. Tu música.*  
> *Your gravity. Your journey. Your music.*

## Mi Órbita y una galaxia importada

En **Mi Órbita**, el sol te representa y la puntuación personal influye en las distancias. En una [playlist importada](https://github.com/sr3m/sonexo/wiki/Playlists), el sol dice **Playlist** y los planetas parten con el mismo peso. Los favoritos de tu cuenta no se agregan automáticamente. Puedes guardar una canción con el corazón sin guardar el resto de la lista.

Las lunas siguen trayectorias alrededor de su planeta. La cámara prioriza los sistemas cercanos para limitar el trabajo en cada fotograma. Desplaza la vista para cambiar de zona. En ambas vistas, **Ruta de afinidad** recorre las canciones centrales y **Affinity Loop** puede avanzar hacia las lunas. Solo la vista personal participa en la restauración de la órbita al recargar.

## Construir tu mapa personal

Pulsa el icono dorado de la persona rodeada por una órbita. En escritorio está junto al cubo 3D y en el teléfono junto al menú de tres puntos. El sol amarillo te representa. Tócalo para centrar la vista. Al salir recuperas el encuadre del mapa anterior.

1. Busca una canción. En escritorio pasa el cursor sobre la nota del resultado. En el móvil verás el corazón directamente. Púlsalo sin cerrar los resultados. También puedes mostrar el corazón sobre la portada.
2. Una pista marcada con **Me gusta** o guardada entra de inmediato. También entra cuando sus escuchas y selecciones desde el buscador suman tres. Escribir una consulta por sí solo no añade una selección. Pausar y continuar conserva la misma escucha.
3. Abre las pestañas Canciones, Álbumes, Artistas y Géneros. Cambiar de vista mantiene la cola. Guardar un álbum incorpora ese álbum sin marcar todas sus pistas.
4. Aléjate o pulsa **Descubrir**. En Canciones, las sugerencias aparecen como lunas alrededor de canciones que te gustan. Al pasar el puntero se detiene el grupo. Abre la ficha para ver la relación o pulsa el corazón para incorporarla.

## Fotos en Mi Órbita

Elige **Artistas** para ver las fotos de perfil en los planetas, en los artistas afines y en la lista. También funciona al explorar una [playlist importada](https://github.com/sr3m/sonexo/wiki/Playlists). Al cambiar a **Canciones** o **Álbumes**, cada grabación o disco vuelve a mostrar su portada.

Si ves iniciales, puede que el catálogo no tenga una foto o que los créditos reúnan a varios artistas sin un perfil conjunto. La foto no influye en la afinidad ni en la posición del planeta. Consulta [cómo se eligen las fotos](https://github.com/sr3m/sonexo/wiki/Explorar#fotos-de-artistas).

## Por qué cambia la posición

La puntuación personal suma una base y dos términos de actividad.

**Puntos = base + 2 × log₂(1 + escuchas) + log₂(1 + selecciones en búsquedas)**

La base es 6 con Me gusta, 3 si solo está guardada y 0 en el resto de casos. Guardar y marcar la misma canción aporta 6 puntos de base. El logaritmo reduce la influencia de cada repetición adicional.

| Caso | Base | Escuchas | Selecciones | Puntos |
|---|---:|---:|---:|---:|
| Favorita reciente | 6 | 0 | 0 | 6 |
| Guardada y escuchada | 3 | 3 | 1 | 8 |
| Descubierta en búsquedas | 0 | 0 | 3 | 2 |
| Favorita frecuente | 6 | 7 | 3 | 14 |

Las puntuaciones mayores ocupan las primeras órbitas. Quitar el corazón puede dejar la pista visible si sigue guardada o conserva suficiente actividad.

## Elegir el orden de escucha

**Por afinidad** sigue la clasificación personal. **Ruta afín** sortea el inicio entre las tres primeras y después considera las tres mejores conexiones musicales positivas aún pendientes. Sin conexiones vuelve a la clasificación personal. Solo participan canciones de tu mapa personal.

El sorteo pondera el cuadrado de cada puntuación. Con valores 3, 2 y 1, las probabilidades son 9/14, 4/14 y 1/14. Por eso dos recorridos pueden empezar distinto con la misma biblioteca.

## Controlar los datos

En **Mi perfil → Actividad de Mi Órbita** puedes borrar los recuentos y conservar tus Me gusta. Las canciones que solo calificaban por actividad pueden desaparecer. Los guardados se gestionan por separado. El perfil registra contadores por grabación. Los eventos de órbita omiten el texto escrito en la búsqueda y las horas de reproducción. La búsqueda externa sí puede enviar los términos al catálogo consultado.

[Cuentas y sincronización](https://github.com/sr3m/sonexo/wiki/Perfil) · [Cámara y rendimiento](https://github.com/sr3m/sonexo/wiki/Mapa)

### Código de referencia

[orbit.js](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/src/core/orbit.js) · [orbit.js](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/src/features/account/orbit.js) · [orbit-surface.js](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/src/features/motion/orbit-surface.js)

---

[Afinidad y Loop](https://github.com/sr3m/sonexo/wiki/Afinidad)  ←  **3 de 9**  →  [Cuentas y sincronización](https://github.com/sr3m/sonexo/wiki/Perfil)