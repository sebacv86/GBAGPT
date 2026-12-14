# GBAGPT · Gran Buenos Aires

**[▶ Jugar GBA en el navegador · 0.4.48](https://sebacv86.github.io/GBAGPT/?v=0.4.48)**

Recorré una Buenos Aires ficticia en 3D. Elegí **Rivadavia y Olivera**, un vehículo y **Jugar**. Acercate y mirá el vehículo para subir con **E**.

## En qué hacer foco en la 0.4.48

En el [ensayo de choque a 90 km/h](https://sebacv86.github.io/GBAGPT/?v=0.4.48&ensayo=choque&kmh=90), elegí **FAM01** y mirá la trompa de costado después del impacto.

| Estado | Qué probar | Qué observar |
|---|---|---|
| Listo para probar | En vista exterior, alterná **V** después del golpe. Usá **0** para pasar a primera persona y volver. | El contorno celeste marca las superficies que detectan choques. Se oculta en primera persona. Con **X** vuelve la forma del auto sano. |
| En ajuste | Compará el FAM01 y el DEP01 a [130 km/h](https://sebacv86.github.io/GBAGPT/?v=0.4.48&ensayo=choque&kmh=130). | Mirá cuánto sobresale el guardabarros respecto del contorno. Una diferencia grande que afecte un segundo golpe todavía requiere ajuste. |
| Base para los próximos cambios | Observá **FPS** y **ritmo** durante una colisión. | Si el ritmo baja de ×1,00 aunque los FPS sigan altos, la simulación está tardando en completar los pasos. |

También podés probar la reacción del conductor [en primera persona](https://sebacv86.github.io/GBAGPT/?v=0.4.48&ensayo=choque&vista=primera). El torso se desplaza por el impacto y vuelve al asiento. El cinturón se considera abrochado. Las lesiones siguen pendientes.

**V** está disponible solamente en el ensayo de choque. La partida normal conserva la densidad de tránsito habitual.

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
| E | Subir, cancelar la entrada, bajar a poca velocidad o levantar la moto. Si aparece el aviso de puerta trabada, mantené E durante 1,5 s con el auto detenido |
| X | A pie, traer el vehículo inicial. Al conducir, repararlo y apoyar las ruedas en el piso con el conductor a bordo |
| W y Shift + W | Acelerar de a poco o a fondo |
| A y D | Doblar progresivamente |
| Shift + A o D | Volantazo hacia el lado elegido, incluso al frenar. En autos, 30 % extra de recorrido al inicio, hasta el tope de dirección |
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
