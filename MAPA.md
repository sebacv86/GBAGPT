# GBAGPT · Mapa grande · 0.4.75-dev15

En el menú, elegí **Mapa → Grande** y después uno de los 12 puntos de partida. El mapa pequeño sigue siendo el predeterminado. Al cambiar de mapa se vuelve a cargar la escena y se conservan los ajustes del menú. Dentro del juego, abrí **M** y activá **Colectivos** para ver las líneas y las paradas.

## Qué se puede recorrer

| Zona | Contenido |
|---|---|
| Territorio | Dos islas en una extensión de 7,6 × 5 km. 28 zonas con nombre, 1.638 manzanas y 110 nombres de vías. |
| Oeste | Centro y barrios, puerto, parques, industria, Costanera, autódromo de 4,4 km con boxes y dos estadios. |
| Este | Aeropuerto, zona rural, pueblo y reserva. El puente de Rivadavia une las dos islas a nivel de calle. |
| Red urbana | Grilla de 100 m, avenidas principales cada seis cuadras, cruces, sendas, veredas y 929 intersecciones semaforizadas. |
| Circunvalación | Circuito de 16,25 km para el jugador. Usa parte de la Costanera y la avenida sur. Los tramos exteriores todavía no tienen navegación autónoma. |
| Servicios | 4 hospitales, 4 comisarías, 4 cuarteles, 2 corralones, 7 estaciones de servicio y un helipuerto. Los predios son parte del escenario. |
| Actividades | Universidad, cementerio, mercado de hacienda, shopping, club y espacios verdes. |
| Ciudad | 5.603 casas, 866 torres, 2.007 locales, 688 edificios industriales, 12.115 árboles y 7.154 faroles. |
| Transporte | 6 terminales y 80 paradas con refugio. Las líneas 12, 29, 39, 60, 64 y 109 tienen circuitos dibujados. Falta la operación de los colectivos. |
| Estacionamiento | 22 playas y 198 plazas demarcadas. Faltan rebajes completos y la maniobra autónoma en esas playas. |

## Qué sigue en proyecto

El mapa virtual separa las tres autopistas elevadas, puente elevado, rampas, tréboles y ferrocarril con 12 estaciones. Esos trazados todavía no tienen superficies de circulación, colisión ni navegación. Se excluyeron las diagonales. También faltan los interiores previstos, el funcionamiento de los servicios y los recorridos completos de transporte público.

## Verificación

La red base tiene 1.751 cruces alcanzables de ida y vuelta y 7.368 nodos peatonales conectados. Se controló el pavimento en 131.552 muestras de Circunvalación y 27.015 del autódromo. Son mediciones geométricas y de material. No se midió una vuelta completa de conducción.

En la simulación de 75 s con 600 autos y 10.000 peatones se registraron 2.663 cruces de autos y 7.082 peatonales, sin rojos ni choques en la semilla 381119. La mayor espera fue 45,68 s. El paso en serie tardó en promedio 21,12 ms. No mide los FPS ni garantiza que todas las semillas se comporten igual. Sigue abierta la demora posterior a la reversa en los bloqueos del mapa pequeño.
