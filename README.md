# GBAGPT · Gran Buenos Aires

**[▶ Jugar GBA en el navegador · 0.4.51](https://sebacv86.github.io/GBAGPT/?v=0.4.51)**

Recorré una Buenos Aires ficticia en 3D. Elegí **Rivadavia y Olivera**, un vehículo y **Jugar**. Acercate y mirá el vehículo para subir con **E**.

## En qué hacer foco en la 0.4.51

- **Estabilidad al conducir.** En Rivadavia y Olivera, acelerá en recta y después hacé una curva suave. Mirá el borde del techo y el alerón. Con **0**, repetilo mirando el capó desde adentro. Probá también la moto. El ajuste vale para ambos estilos.
- **Luz y materiales.** Elegí [LowPoly con el DEP01L](https://sebacv86.github.io/GBAGPT/?v=0.4.51&graficos=lowpoly&vehiculo=DEP01L) a las **13:00**. Mirá los ladrillos del cine, los árboles y el paso de los peatones entre sol y sombra. Desde **Esc → Gráficos** podés cambiar a [Original](https://sebacv86.github.io/GBAGPT/?v=0.4.51&graficos=original&vehiculo=DEP01L) sin reiniciar.
- **Asfalto.** Con **C** activá el dron y ajustá su altura con la rueda. Seguí la avenida para ver las manchas y reparaciones de la calzada. El desgaste está concentrado en el centro de los carriles y conserva las marcas viales.
- **Rendimiento.** Empezá con 2.500 personas y 100 autos. Si algo vibra, fijate si el ritmo se mantiene cerca de ×1,00 y si pasa en los dos estilos. Con **F3** podés incluir los detalles en una captura.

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
| Mouse | Girar la cámara. Al conducir vuelve sola después de 1 s sin mover el mouse |
| 0 | Alternar entre primera persona y la vista anterior |
| C y rueda | Activar el dron y cambiar su altura. La rueda también ajusta la escala del mapa |
| Clic derecho a pie, Z y rueda | Mantener para apuntar, alternar la mira con Z y cambiar el aumento con la rueda |
| L | Cámara libre. Volá con WASD, bajá con Q, subí con E y acelerá con Shift. Con P podés recorrer la escena en pausa |
| O e I | Seguir al peatón o conductor cerca del centro de la pantalla y volver al jugador |
| Esc → Gráficos | Alternar Original y LowPoly. La elección se guarda en el navegador |
| H → Cámara | Ajustar sensibilidad e invertir el eje vertical |
| M o Tab | Abrir el mapa y marcar un destino |
| F3 | Mostrar u ocultar los datos para capturas |
| Esc y H | Abrir el menú y consultar los controles |

Podés elegir entre 0, 100, 300 y 600 autos de tránsito y entre 0, 2.500, 5.000 y 10.000 peatones. Tu vehículo se cuenta aparte. El conductor y el vehículo conservan cuerpos independientes. Si al usar X hay que moverlos para despejar un obstáculo, el vehículo se detiene en un lugar libre cercano.

Necesitás una computadora con WebGL 2, teclado y mouse. También podés usar un mando con distribución estándar. En **H** encontrás los controles y la opción de vibración. Para jugar sin conexión, descargá `index.html` de este repositorio y abrilo en el navegador.
