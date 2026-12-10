# Silueta España — ¿Qué provincia es?

Un juego diario de geografía, tipo Worldle, pero de España. Adivina la provincia por su silueta.

## Cómo se juega

- Cada día hay un reto: la misma provincia para todo el mundo ese día.
- Tienes 6 intentos.
- Escribe una provincia en el buscador (hay autocompletado con las 50).
- Cada fallo te dice la distancia en km y la dirección hacia la correcta: ⬆ norte, ⬇ sur, ⬅ oeste, ➡ este y diagonales.
- Al 3er intento se desbloquea una pista: la comunidad autónoma.
- Al 5º intento, otra pista: la capital.
- Al acertar o agotar los intentos, se enseña dónde estaba la provincia en el mapa de España.
- Puedes copiar tu resultado con cuadraditos 🟩🟥 para compartirlo, como en Wordle.
- Hay también un modo práctica, con provincias aleatorias, para no gastar el reto del día.

También guarda tus números en el navegador (localStorage): partidas jugadas, aciertos, racha actual y mejor racha. Sin cuentas ni servidor.

## Cómo probarlo

Abre `index.html` en el navegador. Es un solo archivo, no hace falta instalar nada ni arrancar un servidor.

## Qué hay dentro

- `index.html`: todo el juego en un solo archivo (HTML + CSS + JS).
- `provinces.json`: las 50 provincias con su nombre, comunidad autónoma, capital, centroide y su contorno simplificado.
- `spain-provinces.geojson`: el GeoJSON original sin simplificar, por si se quiere regenerar.

La silueta no está rotada ni deformada, solo escalada para que quepa en pantalla.

## Datos

Contornos de provincias de España en GeoJSON, de `codeforamerica/click_that_hood` (derivado de CartoDB / CNIG), simplificados con Douglas-Peucker para que el archivo pese poco (de 1,4 MB a unos 270 KB).

Ceuta y Melilla no entran como objetivo: su silueta es diminuta y no se distinguiría.

## Provincias vs municipios

El juego empieza con las 50 provincias. Los municipios son 8.131, así que no vale hacerlos todos igual: muchas siluetas serían indistinguibles.

El siguiente paso sensato sería un segundo modo, por ejemplo:
- solo los 100 municipios más poblados,
- solo los municipios de una provincia,
- o solo las capitales de provincia.

## Ideas para seguir

- Modo comunidades autónomas (17 + Ceuta y Melilla).
- Estadísticas por provincia: cuáles aciertas y cuáles fallas.
- Compartir con imagen de la silueta.
- Publicarlo en una web estática (GitHub Pages / Cloudflare Pages) con su dominio.
