# GBAGPT · Gran Buenos Aires

**[▶ Jugar GBA en el navegador · 0.4.5](https://sebacv86.github.io/GBAGPT/?v=0.4.5)**

Recorré una Buenos Aires ficticia en 3D. Elegí **Rivadavia y Olivera**, un vehículo y **Jugar**. Acercate y mirá el vehículo para subir con **E**.

## En qué hacer foco en la 0.4.5

| Estado | Qué probar | Resultado esperado |
|---|---|---|
| Listo | Compará la salida en recta con W y con Shift + W | Los tres aceleran progresivamente y hacen los cambios más tarde a fondo. La moto gana velocidad rápido al arrancar y tarda más en pasar de 60 a 100 km/h |
| Ajuste fino | A 80 km/h soltá W y frená sin doblar, primero con S y luego con Shift + S | Con Shift la distancia se acorta. Espacio tiene la misma respuesta que S |
| Base para las cubiertas | Desde parado, probá Shift + W + A y después repetí una salida en moto con ↓ + Shift + W | El deportivo sostiene el trompo, la moto recupera agarre al dar la vuelta y el piloto puede levantar la rueda delantera al llevar el peso atrás |

### Mediciones en asfalto plano

| Vehículo | 0–50 km/h | 0–100 km/h | 80–0 km/h | 100–0 km/h |
|---|---:|---:|---:|---:|
| Familiar · FAM01 | 3,63 s | 8,71 s | 25,0 m | 38,9 m |
| Deportivo · DEP01 | 2,35 s | 6,01 s | 21,1 m | 33,1 m |
| Moto · MOT01 | 3,87 s | 15,14 s | 34,8 m | 54,2 m |

Para repetirlas, elegí **Rivadavia y Olivera**, **Sin autos** y **Sin gente**. Medimos con Shift en recta, desde que se pulsa la tecla y usando la velocidad sobre el piso (**Real** en F3). Las cifras excluyen la reacción del jugador. El tablero toma el giro de las ruedas y puede diferir de la velocidad real al patinar. La adherencia al límite y los daños siguen en desarrollo.

Para compartir un problema, tocá **F3** antes de sacar la captura o usá **Esc → Copiar diagnóstico** desde cualquiera de las dos vistas. **Ritmo ×1,00** indica que la simulación avanza en tiempo real.

![GBA · Selección de partida en Rivadavia y Olivera](./portada.jpg)

## Controles

| Tecla | Acción |
|---|---|
| W, A, S, D y Shift a pie | Caminar y correr |
| E | Subir, cancelar la entrada, bajar a poca velocidad o levantar la moto |
| X | A pie, traer el vehículo inicial. Al conducir, repararlo y apoyar las ruedas en el piso con el conductor a bordo |
| W y Shift + W | Acelerar de a poco o a fondo |
| A y D | Doblar progresivamente |
| Shift + A o D | Girar más rápido y más cerrado a baja velocidad |
| S o Espacio | Frenar. Al detenerte, mantené medio segundo para poner reversa en auto o caminar hacia atrás en moto |
| Shift + S o Shift + Espacio | Frenar a fondo sin activar la reversa. Sumá A o D para derrapar |
| ↑ y ↓ en moto | Adelantar o atrasar el peso. Para hacer un willy, arrancá con ↓ + Shift + W |
| K, Q y B | Luces, bocina y sonido |
| Mouse | Mirar alrededor |
| C y rueda | Alternar la vista dron y ajustar su altura |
| M o Tab | Abrir el mapa y marcar un destino |
| F3 | Mostrar u ocultar los datos para capturas |
| Esc y H | Abrir el menú y consultar los controles |

La ciudad admite hasta 144 autos y 3.000 peatones en esta prueba. El conductor y el vehículo conservan cuerpos independientes. Si al usar X hay que moverlos para despejar un obstáculo, el vehículo se detiene en un lugar libre cercano.

Necesitás una computadora con teclado, mouse y WebGL 2. Para jugar sin conexión, descargá `index.html` de este repositorio y abrilo en el navegador.
