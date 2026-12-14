# GBAGPT · Gran Buenos Aires

**[▶ Jugar GBA en el navegador · 0.4.35](https://sebacv86.github.io/GBAGPT/?v=0.4.35)**

Recorré una Buenos Aires ficticia en 3D. Elegí **Rivadavia y Olivera**, un vehículo y **Jugar**. Acercate y mirá el vehículo para subir con **E**.

## En qué hacer foco en la 0.4.35

Si tenés un joystick con mapeo estándar, presioná un botón dentro de la página. En **H** podés alternar entre **Teclado** y **Mando**. Los nombres de los botones corresponden a la distribución de Xbox.

| Estado | Qué probar | Resultado esperado |
|---|---|---|
| Listo en pruebas simuladas | [Arrancar desde cero](https://sebacv86.github.io/GBAGPT/?v=0.4.35&ensayo=huellas&kmh=0) con **RT** a distinta presión | El acelerador sube gradualmente. **LT** frena y **B** retrocede |
| Ajuste fino | [Volante a 60 km/h](https://sebacv86.github.io/GBAGPT/?v=0.4.35&ensayo=volante), mover la palanca izquierda y repetir con **RB** | RB es el equivalente de Shift y permite un giro inicial más cerrado |
| Ajuste fino | En la moto, acelerá con **RB + RT** y llevá la palanca izquierda hacia atrás | El piloto carga el peso atrás. Si lo llevás hacia adelante, vuelve a cargar la rueda delantera |
| Requiere un mando físico | Chocar y volver a probar tras desactivar la vibración desde **H** | En mandos y navegadores compatibles se siente un pulso al impactar. Se puede apagar sin silenciar el juego |

Con **A** subís y bajás, con **X** traés o reparás el vehículo y con **Y** cambiás la vista en primera persona. El teclado y el mouse siguen disponibles.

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

Necesitás una computadora con WebGL 2, teclado y mouse. También podés usar un mando con distribución estándar. En **H** encontrás los controles y la opción de vibración. Para jugar sin conexión, descargá `index.html` de este repositorio y abrilo en el navegador.
