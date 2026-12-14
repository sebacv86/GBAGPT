# GBAGPT · Gran Buenos Aires

**[▶ Jugar GBA en el navegador · 0.4.56](https://sebacv86.github.io/GBAGPT/?v=0.4.56)**

Recorré una Buenos Aires ficticia en 3D. Elegí **Rivadavia y Olivera**, un vehículo y **Jugar**. Acercate y mirá el vehículo para subir con **E**.

[Etapas de desarrollo](#etapas-de-desarrollo) · [Controles](#controles)

## En qué hacer foco en la 0.4.56

- **Esquinas y plazas.** En Rivadavia y Olivera, elegí 5.000 o 10.000 peatones y pulsá **C**. Mirá el último tramo del rojo y el primer verde. La fila debe quedarse quieta, dejar paso sobre la vereda y repartirse a lo ancho de la senda. Seguí con el clic central y **O** a dos personas que caminen juntas. La ficha indica a quién acompañan.
- **Avenidas.** Elegí 600 autos. Al llegar a una fila en rojo, mirá si el conductor señaliza y cambia al carril libre. Cuando hay dos filas y una salida obstruida, ambos carriles deben turnarse. Si la obstrucción continúa y hay otro giro legal libre, el conductor puede desviarse.
- **Estacionamiento.** En una avenida, seguí un auto cuya ficha indique que busca estacionamiento. Esperá a que se acerque al cordón derecho, se detenga y señalice antes de reincorporarse. Para dejar de seguirlo pulsá **I**.

## Etapas de desarrollo

**Versión jugable 0.4.56** · 14 de diciembre de 2026

Las etapas 3 y 4 cumplen las diez comprobaciones definidas para el mapa de prueba. Las rutinas de domicilio y trabajo corresponden a la etapa 6.

| Etapa | Sistema | Estado | Disponible en la 0.4.56 | En prueba o pendiente |
|---:|---|---|---|---|
| 0 | Arquitectura y rendimiento | Base operativa | Un HTML autónomo. La física, los peatones y los conductores se calculan en hilos separados. F3 mide el ritmo y el costo de cada tarea. | Validar la meta de 40.000 personas y unos 5.000 vehículos en el mapa completo y en equipos de cuatro núcleos. |
| 1 | Ciudad 3D, cámara y personaje | Mapa de prueba jugable | Dos islas, un puente, 118 manzanas y 1.172 edificios. Ciclo de luz, estilos Original y LowPoly. Vista de hombro, primera persona, dron, cámara libre y seguimiento. | Extender el mapa a 7,6 × 5 km, agregar autopistas e interiores y completar las vistas de pasajero, muerte y helicóptero con las acciones correspondientes. |
| 2 | Manejo de autos y motos | Avanzada | FAM01, DEP01, DEP01L y MOT01. Conductor y vehículo independientes, suspensión, agarre, frenada, derrape, equilibrio y transferencia de peso. | Ampliar la flota y validar las maniobras al límite del agarre en distintos pisos. |
| **3** | **Peatones, sensores y sendas** | **10/10** | Veredas, sendas con varias franjas, rampas en esquinas, filas, acompañantes y accesos a 12 plazas. Sensores para hasta 10.000 peatones. | Ampliar las pruebas a otros mapas y reducir esperas en las esquinas con más demanda. |
| **4** | **Tránsito y conducción por IA** | **10/10** | Hasta 600 autos. Control por acelerador, freno y volante dentro de 500 m, modelo liviano fuera de ese radio. Prioridades, cambios de carril, cremallera, desvíos y estacionamiento en avenidas. | Ampliar la variedad de lugares de estacionamiento. Integrar los viajes con las rutinas de la etapa 6. |
| **5** | **Colisiones, daños y caídas** | Avanzada en vehículos | Daños en carrocería, ruedas, motor, radiador, tanque, puertas, cristales y otras piezas. Reacción del torso al impacto y caída del motociclista con cuerpo articulado. | Completar lesiones localizadas, caídas de peatones y ocupantes sin cinturón. Medir impactos simultáneos con muchos vehículos. |
| **6** | **Rutinas, propietarios y horarios** | Perfiles iniciales | Las fichas muestran nombre, edad, residencia, ocupación y horario de referencia. La acción y el siguiente tramo se actualizan durante el viaje. El conductor figura como dueño provisional. | Vincular domicilio, trabajo, vehículo y horario. Simular la ida y la vuelta según el día y la hora, con entradas y salidas de edificios. |
| **7** | **Transporte público y servicios** | Pendiente | La red vial y las sendas sirven de base para los recorridos. | Incorporar colectivos, taxis con pasajeros, paradas, combinaciones, trenes, servicios municipales y emergencias. |
| 8 | Acción y helicóptero | Pendiente | Hay vistas de cámara preparadas para integrar con estas acciones. | Implementar las mecánicas de acción y el vuelo. |
| 9 | Animación, sonido, navegación e interfaz | Parcial | Animación de marcha, sonido opcional, minimapa con calles, tablero, fichas, ayuda, mapa y diagnóstico. | Integrar GPS con rutas, más animaciones, sonido ambiente, radio e indicadores de juego definitivos. |

### Cómo medimos las etapas 3 y 4

**10 de 10 en cada etapa** equivale al 100 % de estas comprobaciones funcionales. Cada fila tiene el mismo peso. El objetivo de escala de la ciudad completa y las demás etapas se evalúan por separado.

| Área | Etapa 3 · Peatones | Etapa 4 · Tránsito |
|---|---|---|
| 1. Continuidad | Verificada · Los peatones siguen caminando fuera de cámara. | Verificada · Los autos mantienen la marcha al cambiar entre física completa y simulación lejana. |
| 2. Recorrido | Verificada · Uso de veredas, esquinas y sendas del mapa de prueba. | Verificada · Uso de carriles habilitados y giros permitidos en la red actual. |
| 3. Control | Verificada · Los sensores anticipan obstáculos y eligen un desvío. | Verificada · La IA maneja con los mandos del vehículo en el radio de 500 m. |
| 4. Semáforos | Verificada · Se comprueba el tiempo de verde antes de bajar del cordón. | Verificada · Se respeta la línea de frenado y se resuelve la prioridad cuando el semáforo queda fuera de servicio. |
| 5. Convivencia | Verificada · Se detectan vehículos que avanzan, retroceden o se deslizan de costado. | Verificada · Los conductores ceden a los peatones durante el giro y la marcha recta. |
| 6. Congestión | Verificada · Tras la espera en pasos sin semáforo se aprovechan huecos seguros entre autos detenidos. | Verificada · Pide paso el primero de la fila y se comprueba que la salida esté despejada. |
| 7. Capacidad | Verificada · Los sensores permiten simular 10.000 peatones y se contrastaron con las consultas completas. | Verificada · Dos filas pueden avanzar en paralelo con verde. Si una salida está ocupada, la otra puede avanzar. |
| 8. Reparto del espacio | Verificada · Las personas se distribuyen a lo ancho de la senda y dejan lugar al sentido opuesto. | Verificada · Al acercarse a una fila en rojo, comprueba el hueco antes y después del guiño. |
| 9. Filas y bloqueos | Verificada · La fila conserva su posición y deja pasar a quien continúa por la vereda. | Verificada · Dos filas alternan ante una salida obstruida. Un bloqueo prolongado puede generar un desvío legal. |
| 10. Recorridos completos | Verificada · Cruces por rampas, acceso y salida de plazas, acompañantes y ensayo de esquinas concurridas. | Verificada · Busca un lugar alcanzable, descarta espacios ocupados, se estaciona y espera un hueco para salir. |

### Resultados de las pruebas de la 0.4.56

| Prueba | Resultado | Alcance |
|---|---|---|
| Ciudad | 68.725 cruces a pie y 13.855 de vehículos. 123 cambios de carril y 93 salidas de estacionamiento | Nueve partidas de 5 minutos con 2.500 personas y 100 autos |
| Carga máxima del menú | 4.600 cruces a pie y 1.392 de vehículos | Una partida de 75 segundos con 10.000 peatones y 600 autos |
| Peatones | 50 personas en sendas, 54 en filas y otra fila de 18 con un transeúnte que pasa por la vereda | Hasta cuatro personas a la par en ambos sentidos. Ninguna inversión de marcha en los últimos diez segundos de rojo en las filas ensayadas |
| Accesos y acompañantes | 66 y 201 personas cruzaron una calle, entraron a una plaza y volvieron a la vereda | Dos ensayos peatonales de tres minutos con 2.500 y 10.000 personas |
| Conductores | 31 casos de cambio de carril y 10 de confluencia, desvío y estacionamiento | Pruebas dirigidas con física completa y con simulación lejana |

En las diez partidas conjuntas, con el jugador quieto, no se registraron choques entre vehículos ni entradas en rojo. En las nueve de cinco minutos, la mayor espera peatonal fue de 63,17 s y la de un auto fue de 106,72 s. Queda margen para reducir las demoras cuando se acumulan varias filas. Los resultados miden la circulación en estos escenarios. El ritmo y los FPS dependen del equipo y de la escena.

### Cómo probar la versión estable

- **Peatones y tránsito.** Elegí Rivadavia y Olivera, 2.500 peatones y 100 autos. Usá **C** para ver la esquina. Con el clic central abrís la ficha de una persona o un auto. **O** sigue al seleccionado e **I** vuelve al jugador.
- **Rendimiento.** Repetí con 10.000 peatones y 600 autos. El total abarca toda la ciudad. **FPS** mide el dibujo y **ritmo ×1,00** equivale a 60 pasos de simulación por segundo. **F3** muestra esperas y tiempos. Desde **Esc → Gráficos** podés alternar los estilos sin reiniciar.
- **Daños.** Con **X** al volante podés reparar y enderezar el vehículo. A pie, esa misma tecla trae el vehículo inicial a un lugar libre delante del personaje.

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
| Clic central | Seleccionar un peatón o vehículo. Con el mouse capturado, apuntá al centro. En el dron usá la mira. Hacé clic central afuera para cerrar |
| O e I | Seguir la selección y volver al jugador |
| Esc → Gráficos | Alternar Original y LowPoly. La elección se guarda en el navegador |
| H → Cámara | Ajustar sensibilidad e invertir el eje vertical |
| M o Tab | Abrir el mapa y marcar un destino |
| F3 | Mostrar u ocultar los datos para capturas |
| Esc y H | Abrir el menú y consultar los controles |

Podés elegir entre 0, 100, 300 y 600 autos de tránsito y entre 0, 2.500, 5.000 y 10.000 peatones. Tu vehículo se cuenta aparte. El conductor y el vehículo conservan cuerpos independientes. Si al usar X hay que moverlos para despejar un obstáculo, el vehículo se detiene en un lugar libre cercano.

Necesitás una computadora con WebGL 2, teclado y mouse. También podés usar un mando con distribución estándar. En **H** encontrás los controles y la opción de vibración. Para jugar sin conexión, descargá `index.html` de este repositorio y abrilo en el navegador.
