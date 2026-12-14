# GBAGPT · Gran Buenos Aires

**[▶ Jugar GBA en el navegador · 0.4.12](https://sebacv86.github.io/GBAGPT/?v=0.4.12)**

Recorré una Buenos Aires ficticia en 3D. Elegí **Rivadavia y Olivera**, un vehículo y **Jugar**. Acercate y mirá el vehículo para subir con **E**.

## En qué hacer foco en la 0.4.12

En **Rivadavia y Olivera**, tocá **0** antes de subir al vehículo. Probá primero el **DEP01** y después la **MOT01**. También funciona el cero del teclado numérico.

| Estado | Qué probar | Resultado esperado |
|---|---|---|
| Listo | Tocá 0, subí con E, cambiá al dron con C y volvé con C | La cámara vuelve a la primera persona. Tocá 0 otra vez para recuperar la vista exterior |
| Listo | Mantené Espacio hasta detenerte. Sin soltarlo, apretá S y después soltá Espacio | El vehículo se mantiene quieto hasta que soltás el freno. En la moto el piloto retrocede con los pies en punto muerto |
| Listo | Compará Espacio con Shift + Espacio y S con Shift + S | Shift aplica el freno a fondo o aumenta el empuje en reversa. El juego empieza en silencio y B activa o apaga el sonido |
| Ajuste fino | Doblá en primera persona, mirá a un costado con el mouse y seguí avanzando | La mirada acompaña la curva y vuelve gradualmente al frente. Fijate cuánto se ve de la calle, del volante y del manubrio |

Si todavía avanzás, **S** espera hasta que estés casi detenido. Usá **Espacio** para frenar. El freno tiene prioridad sobre W y S. Los espejos todavía no muestran el tránsito de atrás.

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
