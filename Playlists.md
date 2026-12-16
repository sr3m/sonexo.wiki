[Inicio](https://github.com/sr3m/sonexo/wiki/Home)  /  Playlists y galaxias  ·  [Abrir Sonexo](https://www.sonexo.app/)

## Importar una playlist de YouTube

1. Copia el enlace de una playlist pública o no listada en YouTube o YouTube Music. Si lo copias desde un video, comprueba que conserve el parámetro `list=`.
2. En **Más → Tu música**, pulsa **Importar playlist de YouTube**, pega el enlace y elige **Crear galaxia**. También encontrarás el botón en **Mi biblioteca → Mis playlists** y dentro de cada playlist personal o similar. Si prefieres el buscador, pega el enlace en **Buscar** y pulsa **Enter**.
3. Revisa el número de canciones únicas. En **Ver lista** puedes comprobar el orden, escuchar una pista o marcar el corazón individualmente.
4. Acércate a un planeta para explorar sus lunas. Aléjate para recorrer más conexiones. La opción **Explorar** permite pasar al mapa de una canción y volver durante la sesión.

| Elemento | Qué representa |
|---|---|
| Sol «Playlist» | La lista que acabas de importar. |
| Planeta | Una grabación de la lista. Si el motor reconoce varias ediciones como la misma grabación, conserva la primera. |
| Luna | Una sugerencia externa. Una pista con pocos metadatos puede quedarse sin lunas. |
| Enlace | Una afinidad musical calculada con la información disponible. La posición en la lista no mide similitud. |

**En orden** conserva la secuencia de las canciones únicas. **Ruta de afinidad** cambia el orden dentro de la lista. **Affinity Loop** permite seguir las conexiones y descubrir canciones externas. Por ejemplo, si importas A, B, A y C y se reconoce la repetición, la cola en orden sonará A, B y C. Las lunas no se añaden a esa cola.

### Límites y privacidad

Se procesan hasta 100 videos. **Lista parcial** indica que puede haber más entradas. Los videos sin acceso, eliminados o sin información suficiente se omiten. Las grabaciones con títulos ambiguos pueden identificarse de forma aproximada. Para comprobar una lista que devuelve cero resultados, intenta abrirla sin iniciar sesión. Si es privada, Sonexo no podrá leerla por este método.

El servidor recibe el ID de la lista. Importar no solicita permiso para modificar YouTube. La vista es temporal y no añade la lista entera a los favoritos. Para reconstruirla tras cerrar o recargar, vuelve a pegar el enlace. Los Me gusta y las reproducciones mantienen las reglas habituales de tu perfil.

[Implementación y pruebas](https://github.com/sr3m/sonexo/blob/main/docs/README.md#de-la-playlist-a-la-galaxia) · [Diagnóstico](https://github.com/sr3m/sonexo/wiki/API)

## Qué guardar según tu objetivo

| Quieres conservar | Acción | Resultado |
|---|---|---|
| Una pista o álbum | Marca el elemento como guardado. | Aparece en tu biblioteca. Guardar un álbum mantiene su identidad. |
| Tus preferencias musicales | Pulsa el corazón. | Cambia la clasificación de Mi Órbita. |
| Canciones semejantes | Abre **Playlist similar**. | Hasta 15 pistas relacionadas con la referencia. |
| Un tramo de la sesión | Crea una lista de últimas escuchas. | 5, 10, 20 o 50 pistas distintas, en orden de reproducción, según disponibilidad. |
| Un mapa | Pulsa **Compartir**, escribe un nombre y guarda la galaxia. | Miniatura y nombre en tu biblioteca. Puedes abrirla desde Guardados y renombrarla con el lápiz. |

### Interpretar una playlist similar

La selección empieza en el primer nivel y se completa con canciones del catálogo. Excluye el álbum inicial y filtra versiones repetidas. Cada porcentaje usa la referencia original y los ajustes actuales. Una fila antigua sin referencia puede mostrar **Sin datos**. Puedes quitar pistas, cambiar el nombre o pulsar **Reproducir similares**. Guardados conserva la última mezcla en el navegador.

## Exportar paso a paso

1. Abre la lista, revisa las ediciones y ajusta el nombre antes de enviarla.
2. Elige el destino y concede el permiso correspondiente si el proveedor lo solicita.
3. Compara el total confirmado con la selección. Revisa las canciones pendientes y comprueba si ya se creó una lista en destino antes de repetir una transferencia interrumpida.

| Destino | Resultado y posibles diferencias |
|---|---|
| Apple Music | Busca coincidencias en la tienda del suscriptor. Una edición de otro territorio puede faltar. |
| Spotify | Solicita por separado el permiso `playlist-modify-private` y omite las coincidencias ambiguas. |
| YouTube → Crear playlist privada | Pide autorización de Google y añade videos en orden. YouTube Music solo muestra los que reconoce como música. |
| YouTube → Abrir en YouTube | Envía los identificadores disponibles a una cola temporal. El cliente que abre el enlace decide cómo manejarla. Para conservarla, usa la creación privada. |
| Copiar o TXT | Exporta referencias en formato artista - título, una por línea, para revisar o importar en [Soundiiz](https://soundiiz.com/webapp). El archivo carece de audio. |

## Qué revela un enlace de galaxia

**Cualquier persona que tenga el enlace puede abrir el mapa.** El servidor valida la canción central, hasta ocho conexiones de la primera órbita y los indicadores de afinidad. Una misma selección normalizada reutiliza el código. El nombre privado y la miniatura permanecen en la biblioteca.

Los enlaces cortos usan una ruta que empieza por /g. Los antiguos con fragmento #g= siguen siendo compatibles. En desarrollo local los códigos en memoria caducan al reiniciar Node. Para probar un enlace público, ábrelo en una ventana sin sesión y compara el centro y las conexiones iniciales. El destinatario puede seguir explorando con otro encuadre y otros datos de catálogo.

### Código de referencia

[mix.js](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/src/features/playlist/mix.js) · [transfer.js](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/src/features/playlist/transfer.js) · [apple-export.js](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/src/services/apple-export.js) · [spotify.js](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/src/services/spotify.js) · [youtube-export.js](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/src/services/youtube-export.js) · [galaxy.js](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/api/galaxy.js)

---

[Reproducción y video](https://github.com/sr3m/sonexo/wiki/Reproductor)  ←  **6 de 9**  →  [Cámara y rendimiento](https://github.com/sr3m/sonexo/wiki/Mapa)