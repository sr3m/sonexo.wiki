[Inicio](https://github.com/sr3m/sonexo/wiki/Home)  /  Explorar el catálogo  ·  [Abrir Sonexo](https://www.sonexo.app/)

## Elegir un punto de partida

Al abrir Sonexo o pulsar el logo se sortea una pista disponible del Top 20 mundial de Spotify. Cada dispositivo recorre una ronda sin repetir canciones aunque cambien de puesto. Al empezar otra ronda se evita la última pista anterior. Volver desde otra pestaña conserva la sesión. La insignia abre la lista. Si falla la actualización diaria de Kworb, comprueba la fecha de la última lista válida o de la copia incluida.

Pulsa **/** en el teclado o la lupa en el teléfono. El idioma de la interfaz se elige en la cabecera o en **Más opciones**. En automático se usa el primer idioma compatible del dispositivo y, en su defecto, español. Cambiarlo conserva el audio y las puntuaciones. El filtro de idioma musical se ajusta por separado.

| Vista | Cómo recorrerla |
|---|---|
| Canciones | Busca por título o intérprete. En pantalla táctil, toca una vez para inspeccionar la ficha y otra para centrarla. Usa ▶ para escuchar. |
| Álbumes | Centra la portada y haz doble clic o doble toque para abrir el repertorio. Comprueba si es una reedición antes de comparar. |
| Artistas | Con una pista activa puedes seguir a su intérprete. Sin selección, consulta los tres destacados de Billboard Artist 100. Pulsa el centro o **Top 10** para abrir el árbol de canciones. |
| Géneros | Sigue el género de la selección o busca una familia por nombre o alias en inglés o español. Pulsa el centro para filtrar canciones por título, disco o artista. |

En Artistas se consulta primero el catálogo local. A partir de dos caracteres, sin coincidencia exacta, el buscador espera 550 ms antes de consultar iTunes. Los puestos de Billboard, las escuchas acumuladas de una pista y su afinidad son tres medidas distintas. El repertorio disponible puede tener menos de diez entradas.

## Cómo se completa un género

Prueba **Música latina → Música tropical → Bachata → Bachata urbana**. Una familia incorpora pistas de sus subgéneros. Una relación lateral, como la que permite saltar desde Post-rock hasta Shoegaze, sirve para navegar sin transferir el repertorio. El peso del enlace organiza el árbol.

1. Al entrar, el centro y el panel comparten la lista inicial. El mapa puede actualizar el contador sin abrir el panel.
2. Sonexo consulta en paralelo MusicBrainz y el directorio de **iTunes y ListenBrainz**. MusicBrainz examina hasta 30 resultados y exige una etiqueta normalizada coincidente con votos positivos. El cliente procesa hasta 150 filas del directorio. Son límites de entrada y puede haber solapamiento.
3. Las pistas se reúnen por clave. La etiqueta se asocia a la grabación para evitar atribuir un subgénero a todo el álbum. Si ya cambiaste de rama, se descarta la respuesta tardía de la anterior.
4. **Buscando canciones…** indica trabajo pendiente. **Consulta fallida** indica que falló la consulta sin obtener pistas. **Sin coincidencias** se refiere a esta búsqueda. Reintenta o explora la familia superior. Las respuestas parciales o vacías del directorio se descartan de la caché del cliente para facilitar otro intento.

**Ejemplo de verificación.** Abre Bachata, cambia enseguida a Rock y vuelve a Bachata. Comprueba que el contador corresponde al centro visible y que el panel y el mapa concuerdan. Usa **Sorpréndeme** para saltar a otro nodo con repertorio.

### Código de referencia

[network-search.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/features/search/network-search.js) · [musical-network.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/core/musical-network.js) · [artist-tree.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/features/map/artist-tree.js) · [global.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/features/charts/global.js)

---

[Inicio](https://github.com/sr3m/sonexo/wiki/Home)  ←  **1 de 9**  →  [Afinidad y Loop](https://github.com/sr3m/sonexo/wiki/Afinidad)