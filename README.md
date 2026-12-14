# GBAGPT · Gran Buenos Aires

**[▶ Jugar GBA en el navegador · 0.4.8](https://sebacv86.github.io/GBAGPT/?v=0.4.8)**

Recorré una Buenos Aires ficticia en 3D. Elegí **Rivadavia y Olivera**, un vehículo y **Jugar**. Acercate y mirá el vehículo para subir con **E**.

## En qué hacer foco en la 0.4.8

Elegí **Moto · MOT01** en **Rivadavia y Olivera**. Podés usar **Sin autos** y **Sin gente** para ver mejor el movimiento.

| Estado | Qué probar | Resultado esperado |
|---|---|---|
| Listo | Después de un vuelco, esperá a que el piloto se levante. Caminá hasta la moto y usá E, o traela con X | El piloto vuelve a caminar, la moto sigue en el piso hasta que la levantes y podés volver a conducir |
| Ajuste fino | Si la moto sigue de largo, mirá a quién sigue la cámara | El piloto queda a la vista mientras se desliza y se incorpora. El aviso queda arriba, fuera del centro de la acción |
| Base para los daños | Observá el contacto de las manos y los pies con la calle, el cordón y las ruedas | Los brazos y las piernas se doblan al apoyar. Los choques de cada parte todavía no producen lesiones |

Una curva normal o una frenada aislada deberían ser recuperables. Si querés provocar una caída en el juego, podés probar con **Shift + S** a unos 80 km/h y alternar **A** y **D** cada 0,4 s. El resultado depende de la velocidad y del momento en que cambiás de lado.

Durante la caída, el piloto conserva su movimiento y la moto sigue su propia trayectoria. Para volver a ponerse de pie, el piloto espera a bajar la velocidad y busca espacio. **E** y **X** quedan disponibles al recuperar el control. El manejo de la MOT01 conserva el ajuste de la 0.4.7.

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
