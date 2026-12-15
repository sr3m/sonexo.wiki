[Inicio](https://github.com/sr3m/sonexo/wiki/Home)  /  Afinidad y Loop  ·  [Abrir Sonexo](https://www.sonexo.app/)

## Leer la red

Cada enlace compara sus dos extremos. Si A conecta con B y B con C, el porcentaje junto a C describe B frente a C. Para medir A frente a C abre **Comparar** y fija ambas referencias. La distancia aparente también cambia con la perspectiva, el zoom y el espacio disponible.

## Cómo reproducir un porcentaje

En **Ajustar afinidad**, elige un preajuste o modifica los controles de 0 a 100. Un peso de cero desactiva el criterio. El filtro de idioma restringe qué canciones se consideran. Para repetir una medición conserva edición, filtro, pesos y datos disponibles.

| Criterio | Peso inicial | Señal |
|---|---:|---|
| Estilo e instrumentos | 95 | Etiquetas de estilo y rasgos de pista, excluyendo etiquetas ya utilizadas como género. |
| Género | 90 | Géneros en común. |
| Ritmo y tempo | 60 | exp(−ΔBPM/15). Para un álbum se toma la mediana redondeada con al menos cuatro tempos. |
| Letra | 20 | Texto comparable o temas editoriales disponibles. |
| Época | 8 | Máximo entre cero y 1 − diferencia absoluta de años / 24. |
| Secuencia de acordes | 30 | Orden de raíces y tipos de acorde. |
| Progresión armónica | 75 | Intervalos entre raíces y tipos en cada transición. |
| Estructura | 18 | Orden y repetición de secciones. |

Para las etiquetas, el coeficiente Dice vale dos veces el número de coincidencias dividido entre la suma de los tamaños de ambos conjuntos. Por ejemplo, dos de tres etiquetas compartidas en cada lado dan 4/6. En armonía, Do–Sol–Lam–Fa y Re–La–Sim–Sol conservan los intervalos al transponer, aunque las raíces cambien.

La afinidad es el **promedio ponderado de las similitudes comparables**, multiplicado por 100. El motor ordena con precisión interna en escala de 0 a 24 y redondea para mostrar el resultado.

**Ejemplo calculado.** Activa solo género y tempo. Con género idéntico y 15 BPM de diferencia, el resultado es 100 × (90 + 60 × exp(−1)) / 150 ≈ **75 %**. Si falta el tempo, queda 90/90 = **100 %** con un único dato. Si hay tempo idéntico y el género medido vale cero, queda 60/150 = **40 %**. Sin datos comparables aparece un guion.

## Cuándo se enciende la estrella

- **Conexión directa.** Requiere puntuación positiva y una señal activa, por ejemplo una etiqueta compartida, hasta 10 BPM de diferencia, secuencia o progresión ≥ 50 % o estructura ≥ 60 %. Con género en 70 o más se restringen los cruces de la familia del metal. Baja ese peso para ampliar la exploración.
- **Estrella llena.** El umbral previo al redondeo es 50 %, con al menos dos criterios musicales y una base de estilo ≥ 40 %, género ≥ 50 % o secuencia o progresión ≥ 50 %. Estilo e instrumentos cuentan juntos. El año y el intérprete por sí solos no completan esa evidencia.
- **Evidencia por pista.** Con tempo, letra o composición activos se busca además una señal habilitada, como diferencia ≤ 10 BPM, perfil compartido, temas de letra ≥ 25 %, secuencia o progresión ≥ 50 % o estructura ≥ 80 %.
- **Estimación de catálogo.** En lanzamientos externos distintos sin perfiles instrumentales ni tempo, acordes, progresión o estructura comparables existe una excepción con estilo y género ≥ 75 % cada uno y total ≥ 80 %. La ficha indica la estimación.
- **Contorno.** En Canciones identifica la mejor conexión directa válida cuando ninguna alcanza la estrella llena. Sin candidatas válidas puede faltar la estrella. Alejar el mapa mantiene la referencia de la primera capa.

## Cambiar de propuesta o continuar escuchando

**Shuffle Affinity** cambia las propuestas sin mover el punto de partida. **Restaurar afinidad** recupera la selección anterior. **Mayor afinidad** permite revisar hasta cinco alternativas medidas desde el mismo origen de rama.

**Affinity Loop** busca la mejor conexión elegible del primer nivel. Descarta la referencia, el origen, lo ya programado y los intentos fallidos. Puede ampliar el conjunto antes de aceptar evidencia menor. La candidata pendiente y la pista confirmada se mantienen separadas. La cola, el indicador y la animación comparten la elección.

Para evitar que una canción se recomiende a sí misma, la clave normaliza el artista principal, el título, créditos invitados y marcas como Live, En vivo, Acoustic o Remastered. La búsqueda manual conserva las ediciones. Un título alternativo puede escapar al filtro y dos arreglos con el mismo nombre pueden agruparse.

[Ejercicio con el catálogo](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/README.md#ejemplo-reproducible-con-dos-canciones) · [Reproducción y video](https://github.com/sr3m/sonexo/wiki/Reproductor)

### Código de referencia

[affinity.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/core/affinity.js) · [versions.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/core/versions.js) · [shuffle-affinity.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/core/shuffle-affinity.js) · [next-in-loop.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/features/player/next-in-loop.js) · [affinity-loop.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/src/features/player/affinity-loop.js)

---

[Explorar el catálogo](https://github.com/sr3m/sonexo/wiki/Explorar)  ←  **2 de 9**  →  [Mi Órbita](https://github.com/sr3m/sonexo/wiki/Mi-Orbita)