# GBAGPT · Gran Buenos Aires

**[▶ Jugar GBA en el navegador · 0.4.54](https://sebacv86.github.io/GBAGPT/?v=0.4.54)**

Recorré una Buenos Aires ficticia en 3D. Elegí **Rivadavia y Olivera**, un vehículo y **Jugar**. Acercate y mirá el vehículo para subir con **E**.

[Etapas de desarrollo](#etapas-de-desarrollo) · [Controles](#controles)

## En qué hacer foco en la 0.4.54

- **Ritmo de la ciudad.** Elegí Corralón municipal, 07:30, DEP01, 10.000 peatones y 600 autos. Mirá si el ritmo se acerca a ×1,00 y si cambia después de dos o tres minutos. La densidad se reparte por la ciudad.
- **Comparar estilos.** Alterná [Original](https://sebacv86.github.io/GBAGPT/?v=0.4.54&graficos=original&vehiculo=DEP01L) y [LowPoly](https://sebacv86.github.io/GBAGPT/?v=0.4.54&graficos=lowpoly&vehiculo=DEP01L) desde **Esc → Gráficos**. Para ver la diferencia en la cantidad de triángulos del auto, elegí el DEP01 normal. El DEP01L ya usa una malla liviana.
- **Diagnóstico.** Pulsá **F3**. El paso y sus componentes ahora cubren el mismo segundo. La física espera a peatones y conductores, que calculan en paralelo. En **Esc → Copiar diagnóstico** se incluye el promedio del mayor de los dos tiempos en cada paso. La columna Resto incluye el tiempo que falta para completar el paso.

Podés inspeccionar una persona o un auto con el clic central y seguirlos con **O**. Volvé con **I**. Se siguen afinando las filas en las esquinas. Los perfiles de la ficha y los propietarios son provisionales. Los viajes completos y los sistemas de vida, búsqueda y munición quedan pendientes.

## Etapas de desarrollo

**Versión jugable 0.4.54** · 14 de diciembre de 2026

El enlace **Jugar** abre la versión estable. Las mejoras marcadas *en prueba* se están evaluando localmente. La próxima versión jugable requiere que **peatones y tránsito alcancen al menos el 90 % operativo cada uno** en el mapa de prueba.

| Etapa | Sistema | Estado | Disponible en la 0.4.54 | En prueba o pendiente |
|---:|---|---|---|---|
| 0 | Arquitectura y rendimiento | Base operativa | Un HTML autónomo. La física, los peatones y los conductores se calculan en hilos separados. F3 mide el ritmo y el costo de cada tarea. | Validar la meta de 40.000 personas y unos 5.000 vehículos en el mapa completo y en equipos de cuatro núcleos. |
| 1 | Ciudad 3D, cámara y personaje | Mapa de prueba jugable | Dos islas, un puente, 118 manzanas y 1.172 edificios. Ciclo de luz, estilos Original y LowPoly. Vista de hombro, primera persona, dron, cámara libre y seguimiento. | Extender el mapa a 7,6 × 5 km, agregar autopistas e interiores e completar las vistas de pasajero, muerte y helicóptero con las acciones correspondientes. |
| 2 | Manejo de autos y motos | Avanzada | FAM01, DEP01, DEP01L y MOT01. Conductor y vehículo independientes, suspensión, agarre, frenada, derrape, equilibrio y transferencia de peso. | Ampliar la flota y validar las maniobras al límite del agarre en distintos pisos. |
| **3** | **Peatones, sensores y sendas** | **Avanzada** | Hasta 10.000 peatones en la ciudad. Caminan por veredas, calculan si alcanza el verde y detectan obstáculos, marcha atrás y derrapes. La ficha indica por qué esperan. | *En prueba* el uso del ancho de la senda, el cruce en ambos sentidos y la espera sin oscilaciones. Falta validar las esquinas más concurridas en recorridos largos. |
| **4** | **Tránsito y conducción por IA** | **Avanzada** | Hasta 600 autos. En 500 m usan la física del jugador mediante acelerador, freno y volante. Más lejos mantienen el recorrido con un modelo liviano. Respetan prioridades, ceden a peatones y comprueban el espacio de salida. | *En prueba* el cambio a un carril libre antes del semáforo. Faltan alternancia en estrechamientos, desvíos ante bloqueos largos, estacionamiento autónomo y viajes con destino. |
| **5** | **Colisiones, daños y caídas** | Avanzada en vehículos | Daños en carrocería, ruedas, motor, radiador, tanque, puertas, cristales y otras piezas. Reacción del torso al impacto y caída del motociclista con cuerpo articulado. | Completar lesiones localizadas, caídas de peatones y ocupantes sin cinturón. Medir impactos simultáneos con muchos vehículos. |
| **6** | **Rutinas, propietarios y horarios** | Perfiles iniciales | Las fichas muestran nombre, edad, residencia, ocupación y horario de referencia. La acción y el siguiente tramo se actualizan durante el viaje. El conductor figura como dueño provisional. | Vincular domicilio, trabajo, vehículo y horario. Simular la ida y la vuelta según el día y la hora, con entradas y salidas de edificios. |
| **7** | **Transporte público y servicios** | Pendiente | La red vial y las sendas sirven de base para los recorridos. | Incorporar colectivos, taxis con pasajeros, paradas, combinaciones, trenes, servicios municipales y emergencias. |
| 8 | Acción y helicóptero | Pendiente | Hay vistas de cámara preparadas para integrar con estas acciones. | Implementar las mecánicas de acción y el vuelo. |
| 9 | Animación, sonido, navegación e interfaz | Parcial | Animación de marcha, sonido opcional, minimapa con calles, tablero, fichas, ayuda, mapa y diagnóstico. | Integrar GPS con rutas, más animaciones, sonido ambiente, radio e indicadores de juego definitivos. |

### Cómo medimos las etapas 3 y 4

En la versión estable, **7 de 10 comprobaciones** están verificadas para peatones y **7 de 10** para tránsito. Cada una requiere una prueba reproducible. Una comprobación parcial o pendiente queda fuera del recuento. El objetivo para la próxima versión es **9 de 10 en cada etapa**, con pruebas conjuntas de circulación. Este indicador mide la funcionalidad del mapa de prueba. La escala de la ciudad completa se evalúa aparte.

| Área | Etapa 3 · Peatones | Etapa 4 · Tránsito |
|---|---|---|
| 1. Continuidad | Verificada · Los peatones siguen caminando fuera de cámara. | Verificada · Los autos mantienen la marcha al cambiar entre física completa y simulación lejana. |
| 2. Recorrido | Verificada · Uso de veredas, esquinas y sendas del mapa de prueba. | Verificada · Uso de carriles habilitados y giros permitidos en la red actual. |
| 3. Control | Verificada · Los sensores anticipan obstáculos y eligen un desvío. | Verificada · La IA maneja con los mandos del vehículo en el radio de 500 m. |
| 4. Semáforos | Verificada · Se comprueba el tiempo de verde antes de bajar del cordón. | Verificada · Se respeta la línea de frenado y se resuelve la prioridad cuando el semáforo queda fuera de servicio. |
| 5. Convivencia | Verificada · Se detectan vehículos que avanzan, retroceden o se deslizan de costado. | Verificada · Los conductores ceden a los peatones durante el giro y la marcha recta. |
| 6. Congestión | Verificada · Tras la espera en pasos sin semáforo se aprovechan huecos seguros entre autos detenidos. | Verificada · Pide paso el primero de la fila y se comprueba que la salida esté despejada. |
| 7. Capacidad | Verificada · Los sensores permiten simular 10.000 peatones y se contrastaron con las consultas completas. | Verificada · Dos filas pueden avanzar en paralelo con verde. Si una salida está ocupada, la otra puede avanzar. |
| 8. Reparto del espacio | En prueba · Las personas se reparten a lo ancho y dejan lugar al sentido contrario. | En prueba · Al acercarse a una cola en rojo, el conductor que sigue derecho busca un carril libre, señala y comprueba el hueco dos veces. |
| 9. Filas y bloqueos | En prueba · La fila conserva su posición sin bloquear a quien sigue por la vereda. | Parcial · Falta alternar el paso al reducirse los carriles y resolver bloqueos prolongados. |
| 10. Recorridos completos | Parcial · Falta validar en conjunto esquinas saturadas, accesos, rampas y acompañantes. | Parcial · Faltan búsqueda de estacionamiento, llegada y salida autónomas. |

### Resultados de las pruebas

| Prueba | Resultado | Alcance |
|---|---|---|
| Sensores peatonales | 851.976 consultas con resultados idénticos a la comprobación completa | 14 escenarios con obstáculos, peatones y autos |
| Ciudad con 10.000 peatones y 600 autos | Original a 143,6 FPS y ritmo ×0,994. LowPoly a 143,9 FPS y ritmo ×0,993 | Edge a 1920 × 917, DEP01 detenido en Rivadavia y Olivera. Cuatro muestras de siete segundos por estilo |
| Partida de 168 segundos en el Corralón | Ritmo ×0,981 entre los segundos 158 y 166 | Misma densidad, LowPoly y DEP01 detenido. El rendimiento al manejar y con choques puede variar |
| Cruces en paralelo, en prueba | 50 personas en cuatro grupos. Hasta tres a la par en un sentido y cuatro en total con flujo opuesto | Dos orientaciones de senda. Se registró una separación mínima de 58,4 cm entre centros |
| Espera en fila, en prueba | 54 personas cruzaron en verde. Cero inversiones de marcha durante los últimos diez segundos de rojo | Tres filas de 18 personas con llegada recta y giros a ambos lados |
| Cambio de carril, en prueba | 31 escenarios dirigidos aprobados | Incluye autos que se acercan por detrás, peatones en el trayecto y cancelación de la maniobra |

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
