# GBAGPT · Gran Buenos Aires

**[▶ Jugar GBA en el navegador · 0.4.10](https://sebacv86.github.io/GBAGPT/?v=0.4.10)**

Recorré una Buenos Aires ficticia en 3D. Elegí **Rivadavia y Olivera**, un vehículo y **Jugar**. Acercate y mirá el vehículo para subir con **E**.

## En qué hacer foco en la 0.4.10

En el juego, elegí **Familiar · FAM01** o **Deportivo · DEP01**. Para la primera prueba usá **Sin autos** y **Sin gente**. Podés activar **F3** para ver los ángulos de las ruedas que quedaron torcidas. DI y DD son las delanteras izquierda y derecha. TI y TD son las traseras.

| Estado | Qué probar | Resultado esperado |
|---|---|---|
| Listo | Con el auto dañado, apretá X al volante y acelerá en una recta sin girar | Se recuperan los cuatro apoyos, desaparece el aviso de desalineación de F3 y el auto vuelve a ir derecho |
| Ajuste fino | En una calle despejada, golpeá con una sola punta del frente un poste y después avanzá con W sin A ni D. Repetí con la otra punta | Si el golpe alcanza la rueda, cambia la trayectoria. Al cambiar de lado también debería cambiar el sentido del desvío |
| Base para las averías | Compará un toque leve con un golpe fuerte en la misma esquina | Puede haber chapa abollada con la dirección intacta. Si cede el anclaje de la rueda, cambia el manejo |

La IA usa las mismas fuerzas por rueda que el jugador. Traer el auto con **X** a pie conserva el daño. Los pinchazos, el desprendimiento de piezas y la rotura de vidrios siguen pendientes.

### Aceleración y frenado a fondo

| Vehículo | 0–50 km/h | 0–100 km/h | 80–0 km/h | 100–0 km/h |
|---|---:|---:|---:|---:|
| Familiar · FAM01 | 3,64 s | 8,71 s | 25,0 m | 38,9 m |
| Deportivo · DEP01 | 2,35 s | 6,01 s | 21,1 m | 33,1 m |
| Moto · MOT01 | 2,15 s | 11,01 s | 38,0 m | 57,9 m |

Medimos en asfalto plano con Shift, desde que se pulsa la tecla y usando la velocidad sobre el piso (**Real** en F3). Las cifras excluyen la reacción del jugador. El tablero toma el giro de las ruedas y puede diferir de la velocidad real al patinar.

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
