[Inicio](https://github.com/sr3m/sonexo/wiki/Home)  /  API y diagnóstico  ·  [Abrir Sonexo](https://www.sonexo.app/)

## Lectura de playlists y conexión de TV

| Solicitud | Contrato | Resultado |
|---|---|---|
| GET `/api/youtube?playlist=ID` | Solo un parámetro. El ID admite entre 10 y 100 letras ASCII, dígitos, guiones y guiones bajos. | `videos` contiene objetos con `id`, `title` y `channel`. El indicador `partial` avisa que podrían faltar entradas. |
| POST `/api/galaxy?tv=1` | Señalización cifrada del enlace de TV. En modo de compatibilidad transporta el último estado cifrado. | Caducidad de 180 segundos para señalización y 30 segundos para estado. |

El importador consulta hasta dos páginas de 50 elementos con la clave de servidor cuando está disponible. El respaldo público lee el contenido inicial de YouTube, tanto en la variante de escritorio como en la móvil. Si falla, prueba el feed Atom, que suele devolver una ventana más pequeña. Cuando se usa Atom, el resultado se marca como parcial incluso si no se conoce el total. El servidor descarta IDs duplicados. La interfaz agrupa además las grabaciones que reconoce como equivalentes.

- **400**. Revisa el identificador y elimina parámetros extra. **403** y **405** indican un origen o método rechazado.
- **404**. Comprueba que haya entradas visibles sin iniciar sesión. También puede ocurrir si la fuente pública no suministra datos utilizables.
- **429**. El límite de lectura es de 30 solicitudes de playlist por minuto por instancia. Espera antes de repetir.
- **503**. Error temporal al consultar la fuente. Comprueba conectividad y disponibilidad de YouTube.

[Servidor de YouTube](https://github.com/sr3m/sonexo/blob/main/api/youtube.js) · [Señalización de TV](https://github.com/sr3m/sonexo/blob/main/server/tv-signal.js) · [Guía de importación](https://github.com/sr3m/sonexo/wiki/Playlists)

## Referencia HTTP

Las rutas pertenecen a la aplicación. Los ejemplos usan el servidor local de [Desarrollo y pruebas](https://github.com/sr3m/sonexo/wiki/Desarrollo). Cada enlace de la primera columna abre el manejador de la versión documentada.

| Ruta | Método y entrada | Qué devuelve o hace |
|---|---|---|
| [/api/chart](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/api/chart.js) | GET o HEAD | Top 20 global con fecha y fuente. Cada entrada de tracks contiene rank, title y artist. Se conservan los campos del primer puesto por compatibilidad. |
| [/api/artists](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/api/artists.js) | GET o HEAD | Tres primeros del Billboard Artist 100 en orden, fecha y fuente. snapshot indica una copia de respaldo cuando vale true. |
| [/api/streams](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/api/streams.js) | GET o HEAD, artist opcional | Reproducciones acumuladas por artista y canción. Los informes individuales requieren un identificador admitido. |
| [/api/search](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/api/search.js) | GET con un solo parámetro entre term, artist, id, artistId o genre | Busca catálogo, artista, identificador o directorio de género. Los términos de texto term y artist admiten entre 2 y 140 caracteres normalizados. |
| [/api/lyrics](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/api/lyrics.js) | GET o HEAD con artist, title y opcionalmente album | Letra, indicador instrumental y referencia de la fuente cuando existe. Una búsqueda sin coincidencia devuelve 404. |
| [/api/preview](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/api/preview.js) | GET o HEAD con artist y title. Admite album, appleId, country y play=1 | Metadatos de muestra o redirección 307 al audio de Apple. Una petición inválida puede devolver 400, una muestra ausente 404 y un fallo del catálogo 502. |
| [/api/youtube](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/api/youtube.js) | GET con artist y title. Admite artistId, mbid, details=1 y exclude | Identificador preferido cuando existe y alternativas. details=1 incluye hasta cinco candidatos. exclude admite hasta cinco identificadores separados por coma. |
| [/api/musickit](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/api/musickit.js) | GET desde la aplicación | Token de desarrollador y caducidad. Si la firma no está disponible devuelve 503. La clave privada permanece en el servidor. |
| [/api/galaxy](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/api/galaxy.js) | POST para guardar la selección pública o GET con id para consultarla | Código de mapa o selección asociada. La ruta pública usa g seguida de doce caracteres del código. |
| [/api/profile](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/api/profile.js) | POST con JSON del mismo origen | Gestiona proveedores, registro, sesión, preferencias y actividad privada. |
| [/api/auth](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/api/auth.js) | Retorno del proveedor de identidad | Procesa el resultado del acceso o vinculación. Debe coincidir con la URL de retorno registrada. |

## Consultas de lectura en desarrollo

```bash
base='http://127.0.0.1:3000'
curl -i "$base/api/chart"
curl -i "$base/api/artists"
curl -iG "$base/api/search" --data-urlencode 'genre=bachata'
curl -iG "$base/api/preview" --data-urlencode 'artist=The Weeknd' --data-urlencode 'title=Blinding Lights'
```

Comprueba el estado HTTP y después la fecha, la fuente y los identificadores. Los resultados externos cambian con el territorio y el tiempo. Una lista disponible puede ser una copia previa. Las cachés en memoria pertenecen a cada instancia.

### Diagnosticar un género incompleto

El [directorio](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/server/genre-catalog.js) combina hasta 100 entradas de iTunes con la resolución de hasta 50 identificadores únicos de ListenBrainz. En iTunes puede usar la lista de la categoría o una consulta por género. La respuesta de género contiene **tag**, **results** y **partial**. Si solo responde una fuente, conserva los resultados utilizables. El cliente valida la etiqueta y consulta además MusicBrainz por otra vía. El total visible puede superar el de la respuesta HTTP o reducirse al reunir ediciones.

### Sincronización del perfil

- **providers** consulta los accesos habilitados. **authorize** inicia el flujo de identidad. **register** y **login** gestionan la cuenta local. **read** recupera el estado de la sesión y la revisión.
- **update** exige nombre, revisión vigente y cambios admitidos. Al guardar se incrementa la revisión. **orbit** acepta lotes de 1 a 16 eventos con identificadores para reconocer reintentos. Los eventos admiten like, play, search y clear. Un lote ya aplicado puede confirmarse sin duplicar escuchas.
- **logout** cierra la sesión. **delete** elimina la cuenta y requiere la comprobación correspondiente al método original. Evita usar esta operación como prueba de conectividad.

| Estado | Próxima comprobación |
|---|---|
| 400 | Revisa campos, longitud, identificadores, número de parámetros o tamaño del lote. |
| 401 | Comprueba la sesión y la confirmación de identidad. |
| 409 | Distingue entre nombre ocupado, identidad ya vinculada y revisión desactualizada. En este último caso, vuelve a leer antes de conciliar cambios. |
| 413 | Revisa el tamaño del perfil o la actividad. Dividir eventos puede ayudar con el envío, pero el documento final también tiene un límite. |
| 429 | Espera antes de reintentar y evita peticiones simultáneas repetidas. |
| 502 o 503 | Identifica el servicio afectado. Comprueba la fuente externa, la configuración de firma o el acceso al almacenamiento privado según la ruta. |

Para reportar un problema incluye la vista, navegador, orientación, pasos, resultado esperado, estado HTTP y hora aproximada. Elimina cookies, códigos de autorización, tokens y contenido privado antes de compartir registros.

### Código de referencia

[server.mjs](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/server.mjs) · [profiles.js](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/server/profiles.js) · [private-json.js](https://github.com/sr3m/sonexo/blob/f9d182a813dc62c33680e390d13d552ada50f731/server/private-json.js)

---

[Desarrollo y pruebas](https://github.com/sr3m/sonexo/wiki/Desarrollo)  ←  **9 de 9**  →  [Inicio](https://github.com/sr3m/sonexo/wiki/Home)