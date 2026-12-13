# GBAGPT · Gran Buenos Aires

**[▶ Jugar GBA en el navegador · 0.4.2](https://sebacv86.github.io/GBAGPT/?v=0.4.2)**

Recorré una Buenos Aires ficticia en 3D. Elegí **Rivadavia y Olivera**, un vehículo y **Jugar**. Acercate y mirá el vehículo para subir con **E**.

## En qué hacer foco en la 0.4.2

| Estado | Qué probar | Resultado esperado |
|---|---|---|
| Listo | Mirá debajo del reloj y tocá F3 dos veces | Siempre ves FPS y ritmo. Los datos extra aparecen para la captura y se vuelven a ocultar |
| Listo | Presioná X durante un willy y soltá las flechas | La moto vuelve al piso con el piloto en el asiento. En espacio libre conserva el rumbo y el avance |
| Ajuste fino | Doblá en moto a 20–50 km/h | Deberías poder cerrar más la curva sin que la inclinación arranque de golpe |
| Base para las cubiertas | En una avenida libre del juego, soltá Shift y doblá primero con W y después sin W | El vehículo debería seguir la curva sin cruzarse solo. El radio sigue creciendo con la velocidad |

El modelo de neumáticos sigue en desarrollo. En esta etapa alcanza con detectar deslizamientos inesperados en asfalto. Todavía faltan los daños por pieza.

Para compartir un problema, tocá **F3** antes de sacar la captura o usá **Esc → Copiar diagnóstico** desde cualquiera de las dos vistas. **Ritmo ×1,00** indica que la simulación avanza en tiempo real.

![GBA · Selección de partida en Rivadavia y Olivera](./portada.jpg)

## Controles

| Tecla | Acción |
|---|---|
| W, A, S, D y Shift a pie | Caminar y correr |
| E | Subir, cancelar la entrada, bajar a poca velocidad o levantar la moto |
| X | A pie, traer el vehículo inicial. Al conducir, repararlo y apoyar las ruedas en el piso con el conductor a bordo |
| W y Shift + W | Acelerar de a poco o a fondo |
| A y D | Doblar |
| S o Espacio | Frenar. Mantené cualquiera medio segundo al detenerte para retroceder |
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
