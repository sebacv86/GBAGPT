# GBAGPT · Gran Buenos Aires

**[▶ Jugar GBA en el navegador · 0.4.13](https://sebacv86.github.io/GBAGPT/?v=0.4.13)**

Recorré una Buenos Aires ficticia en 3D. Elegí **Rivadavia y Olivera**, un vehículo y **Jugar**. Acercate y mirá el vehículo para subir con **E**.

## En qué hacer foco en la 0.4.13

En **San Jacinto**, elegí **DEP01**, **Sin gente** y **Sin autos**. Subí con **E** y mantené **Shift + W** hacia la defensa de la costa. Repetí con el **FAM01**.

| Estado | Qué probar | Resultado esperado |
|---|---|---|
| Listo | Observá el tablero tras el golpe y tocá F3 | Si el frente se hundió en la zona del radiador, aparece el aviso de fuga. F3 muestra el nivel de líquido, la temperatura y la potencia disponible |
| Listo | Seguí acelerando contra la defensa. Cuando se funda el motor, presioná X al volante y salí con S | El motor pierde potencia antes de apagarse. Tras la reparación vuelve a arrancar y se puede retroceder |
| Ajuste fino | Mirá el vapor desde el exterior y cambiá a primera persona con 0 | Se distingue la avería. El vapor baja de intensidad desde el habitáculo para que se vea la calle |
| Base para daños mecánicos | Antes de que se funda, bajá con E, esperá y volvé a subir | Se enfría al apagarlo y conserva la fuga. Traerlo con X desde afuera mantiene el daño |

El tiempo de calentamiento está acelerado para el juego. En el ensayo con un golpe fuerte y carga sostenida, el deportivo se fundió en unos 20 segundos. La duración cambia con la rotura, el acelerador y la velocidad.

### Aceleración y frenado a fondo

| Vehículo | 0–50 km/h | 0–100 km/h | 80–0 km/h | 100–0 km/h |
|---|---:|---:|---:|---:|
| Familiar · FAM01 | 3,64 s | 8,71 s | 25,0 m | 38,9 m |
| Deportivo · DEP01 | 2,35 s | 6,01 s | 21,1 m | 33,1 m |
| Moto · MOT01 | 2,15 s | 11,01 s | 38,0 m | 57,9 m |

Medimos en asfalto plano con Shift, desde que se pulsa la tecla y usando la velocidad sobre el piso (**Real** en F3). Las cifras excluyen la reacción del jugador. El tablero toma el giro de las ruedas y puede diferir de la velocidad real al patinar.

Para compartir un problema, tocá **F3** antes de sacar la captura o usá **Esc → Copiar diagnóstico** desde cualquier vista. **Ritmo ×1,00** indica que la simulación avanza en tiempo real.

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
| Espacio | Frenar y mantener detenido |
| Shift + Espacio | Frenar a fondo. Sumá A o D para derrapar |
| S | Reversa en auto o retroceder con los pies en moto |
| Shift + S | Reversa a fondo o empujar con más fuerza en moto |
| ↑ y ↓ en moto | Adelantar o atrasar el peso. Para hacer un willy, arrancá con ↓ + Shift + W |
| K y Q | Faros y bocina |
| B | Activar o silenciar el sonido. Empieza apagado |
| Mouse | Mirar alrededor |
| 0 | Alternar entre primera persona y la vista anterior |
| C | Activar el dron o volver a la vista anterior |
| Rueda | Cambiar la altura del dron o la escala del mapa |
| M o Tab | Abrir el mapa y marcar un destino |
| F3 | Mostrar u ocultar los datos para capturas |
| Esc y H | Abrir el menú y consultar los controles |

La ciudad admite hasta 144 autos y 3.000 peatones en esta prueba. El conductor y el vehículo conservan cuerpos independientes. Si al usar X hay que moverlos para despejar un obstáculo, el vehículo se detiene en un lugar libre cercano.

Necesitás una computadora con teclado, mouse y WebGL 2. Para jugar sin conexión, descargá `index.html` de este repositorio y abrilo en el navegador.
