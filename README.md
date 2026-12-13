# GBAGPT · Gran Buenos Aires

**[▶ Jugar GBA en el navegador · 0.4.4](https://sebacv86.github.io/GBAGPT/?v=0.4.4)**

Recorré una Buenos Aires ficticia en 3D. Elegí **Rivadavia y Olivera**, un vehículo y **Jugar**. Acercate y mirá el vehículo para subir con **E**.

## En qué hacer foco en la 0.4.4

| Estado | Qué probar | Resultado esperado |
|---|---|---|
| Listo | En moto, frená con S o Espacio y mantené la tecla medio segundo más | El piloto retrocede caminando a unos 4 km/h. El tablero indica N. Con Shift, la moto queda frenada |
| Ajuste de manejo | Compará W + A con Shift + W + A desde parado | Con Shift, el deportivo puede sostener un trompo. El familiar cierra más el giro. La moto cruza la cola y recupera agarre al dar la vuelta |
| Base para las cubiertas | Con F3, compará el velocímetro con la lectura **Real** en recta y durante un trompo | En recta a velocidad estable coinciden aproximadamente. Al patinar las ruedas traseras del deportivo, el tablero puede marcar bastante más |

Para tener espacio, elegí **Sin autos** y **Sin gente** en Rivadavia y Olivera. Salí hacia la avenida con **A**. Probá también **A** y **Shift + A** en moto a unos 50 km/h para comparar la rapidez con que se inclina. El agarre al límite y el comportamiento sobre distintos pisos siguen en desarrollo.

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
