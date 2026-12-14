# GBAGPT · Gran Buenos Aires

**[▶ Jugar GBA en el navegador · 0.4.17](https://sebacv86.github.io/GBAGPT/?v=0.4.17)**

Recorré una Buenos Aires ficticia en 3D. Elegí **Rivadavia y Olivera**, un vehículo y **Jugar**. Acercate y mirá el vehículo para subir con **E**.

## En qué hacer foco en la 0.4.17

Elegí **San Jacinto**, **Sin gente** y **Sin autos** para comparar los dos autos con espacio. Con **0** ves la marca superior del volante. Con **F3** podés comparar la velocidad real con la del tablero.

| Estado | Qué probar | Resultado esperado |
|---|---|---|
| Corregido | A 60 km/h, soltá W, doblá con **A** o **D** y sumá **Shift + Espacio** | El volante gira más hacia el lado que elegiste. Mientras sostengas la dirección, las manos siguen el giro aunque la cola derrape |
| Ajuste fino | Soltá solo **Espacio**. Probá de nuevo a 90 km/h con el otro auto | El volante sigue tu orden. Cuando soltás la dirección, la asistencia puede contravolantear para recuperar la trayectoria |
| Ajuste fino | Salí con **W** y probá una vuelta en U sin Shift | El acelerador y la dirección responden antes. Los pesos de los dos modelos se mantienen |
| Base para otros daños | [Abrí el ensayo de puerta](https://sebacv86.github.io/GBAGPT/?v=0.4.17&ensayo=puerta), elegí un auto y tocá **Jugar** | La puerta derecha quedó sin traba tras un golpe lateral. Entrá y salí con **E**, mirá la bisagra y usá **X** desde el asiento para reparar |

Un golpe lateral más fuerte puede arrancar la puerta. A pie, **X** trae el vehículo con sus daños. La deformación del frente en choques a 60 km/h sigue en revisión.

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
| Shift + A o D | Dar un volantazo, también al frenar en curva |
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
