# GBAGPT · Mapa grande · 0.4.75-dev17

En el menú, elegí **Mapa → Grande** y después uno de los 14 puntos de partida. El mapa pequeño sigue siendo el predeterminado. Al cambiar de mapa se vuelve a cargar la escena y se conservan los ajustes del menú. Dentro del juego, abrí **M** y activá **Colectivos** para ver las líneas y las paradas.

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
| Ciudad | 5.596 casas, 866 torres, 2.002 locales, 688 edificios industriales, 12.110 árboles y 7.150 faroles. |
| Transporte | 6 terminales y 80 paradas con refugio. Las líneas 12, 29, 39, 60, 64 y 109 tienen circuitos dibujados. Falta la operación de los colectivos. |
| Estacionamiento | 22 playas y 198 plazas demarcadas. Faltan rebajes completos y la maniobra autónoma en esas playas. |

## Rulo urbano de Lisandro de la Torre

[Abrir en la entrada del rulo](https://sebacv86.github.io/GBAGPT/?v=0.4.75-dev17&mapa=grande&inicio=rulo). El enlace ocupa las dos manzanas al este de la intersección con Rivadavia, en Villa del Puente. Las calles y las sendas de la esquina siguen abiertas.

- **Subida hacia el trébol oeste.** Sobre Lisandro de la Torre en sentido norte, pasá Rivadavia y mantenete a la derecha. El cartel verde **AU 1 Oeste** indica la entrada.
- **Bajada a la ciudad.** Desde el trébol oeste, tomá la AU 1 hacia el este y buscá **L. de la Torre** a la derecha. El rulo desemboca en el carril derecho de la avenida antes del cruce con Rivadavia.

## Autopistas elevadas

[Abrir directamente en el puente](https://sebacv86.github.io/GBAGPT/?v=0.4.75-dev17&mapa=grande&inicio=au1). Para entrar desde la calle, buscá **Acceso** en el [mapa virtual](https://sebacv86.github.io/GBAGPT/mapa.html?v=0.4.75-dev17).

| Vía | Recorrido |
|---|---|
| AU 1 · Del Plata | Este–oeste sobre Rivadavia. Cruza el canal a 9 m y sube hasta 15 m en los dos tréboles. Tiene un retorno en cada extremo. |
| AU 2 · Del Oeste | Eje norte–sur en la isla oeste, a 9 m. Dos rampas conectan con las avenidas a nivel. |
| AU 3 · Del Aeropuerto | Eje norte–sur de la isla este. Tiene otros dos accesos, al norte y al sur. |

Cada autopista tiene tres carriles por mano. Los tréboles suman ocho rulos y ocho conexiones directas. La pendiente máxima del trazado es del 7,92 %. El minimapa distingue la avenida de la autopista según la altura del jugador.

## Qué sigue en proyecto

Queda pendiente la navegación autónoma de los NPC en las autopistas. El ferrocarril con 12 estaciones sigue en proyecto. Se excluyeron las diagonales. También faltan los interiores previstos, el funcionamiento de los servicios y los recorridos completos de transporte público.

## Verificación de la dev17

El DEP01 y el FAM01 completaron el trayecto desde Lisandro de la Torre hasta el trébol oeste, el retorno y la bajada a la avenida. El ensayo se hizo sin tránsito, con las colisiones del mapa y usando acelerador, volante y freno. Se verificaron seis conexiones a nivel de calle y 31.365 puntos de apoyo sobre la red de autopistas. Los NPC siguen circulando por la red urbana a nivel.

## Verificación de la dev16

Con el DEP01 se recorrieron 500 m por el puente elevado y 500 m por la avenida inferior. La prueba incluyó subir, reparar con X y bajar en cada nivel. También se condujo por los cuatro accesos desde la calle y por las 16 ramas de los tréboles. El ensayo de las ramas usó un conductor de prueba y las colisiones de las vías altas, sin tránsito ni edificios. En 30.228 puntos se verificó el apoyo de las ruedas mediante consultas físicas a la calzada.

## Mediciones anteriores de la dev15

La red base tiene 1.751 cruces alcanzables de ida y vuelta y 7.368 nodos peatonales conectados. Se controló el pavimento en 131.552 muestras de Circunvalación y 27.015 del autódromo. Son mediciones geométricas y de material. No se midió una vuelta completa de conducción.

En la simulación de 75 s con 600 autos y 10.000 peatones se registraron 2.663 cruces de autos y 7.082 peatonales, sin rojos ni choques en la semilla 381119. La mayor espera fue 45,68 s. El paso en serie tardó en promedio 21,12 ms. No mide los FPS ni garantiza que todas las semillas se comporten igual. Sigue abierta la demora posterior a la reversa en los bloqueos del mapa pequeño.
