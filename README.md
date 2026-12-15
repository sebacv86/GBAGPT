# GBAGPT · Gran Buenos Aires

**[▶ Jugar en el navegador · 0.4.75-dev17](https://sebacv86.github.io/GBAGPT/?v=0.4.75-dev17)** · [Abrir con el mapa grande](https://sebacv86.github.io/GBAGPT/?v=0.4.75-dev17&mapa=grande) · [Ir al rulo urbano](https://sebacv86.github.io/GBAGPT/?v=0.4.75-dev17&mapa=grande&inicio=rulo) · [Ir al puente elevado](https://sebacv86.github.io/GBAGPT/?v=0.4.75-dev17&mapa=grande&inicio=au1)

[Mapa virtual](https://sebacv86.github.io/GBAGPT/mapa.html?v=0.4.75-dev17) · [Guía del mapa grande](./MAPA.md) · [Plan de IA · dev15](https://sebacv86.github.io/GBAGPT/plan-ia.html?v=0.4.75-dev17) · [Etapas de desarrollo](#etapas-de-desarrollo) · [Controles](#controles)

Recorré una Buenos Aires ficticia en 3D. Elegí **Pequeño** o **Grande**, un punto de partida y un vehículo. Pulsá **Jugar**. El mapa pequeño sigue seleccionado por defecto.

## En qué hacer foco en esta versión de desarrollo

- **Rulo urbano.** Elegí **Grande → Lisandro de la Torre · Rulo AU 1**. Subí al vehículo con **E**, salí despacio y tomá el desvío de la derecha bajo el cartel **AU 1 Oeste**. Seguí por la autopista hacia el trébol de la AU 2. Para volver, tomá el retorno del extremo oeste y buscá la salida **L. de la Torre** a la derecha. El mapa grande tiene 14 puntos de partida.
- **En ajuste.** En el mapa pequeño, dejá un auto atravesado en Rivadavia y Olivera. Observá con el dron si cada conductor busca una salida y si los peatones retoman la senda. Todavía puede haber demoras después de la reversa. Si ocurre, seleccioná el vehículo con el clic central y pulsá **F8** para guardar el registro.
- **Base para transporte.** En el mapa grande, abrí **M → Colectivos**. Se ven seis recorridos y 80 paradas. Los colectivos todavía no circulan. La conducción autónoma en autopistas y el tren siguen pendientes.

## Etapas de desarrollo

| Etapa | Sistema | Estado | Disponible en la 0.4.75-dev17 | En prueba o pendiente |
|---:|---|---|---|---|
| 0 | Arquitectura y rendimiento | Base operativa | Un HTML autónomo. La física, los peatones y los conductores se calculan en hilos separados. F3 mide el ritmo y el costo de cada tarea. | Validar la meta de 40.000 personas y unos 5.000 vehículos en el mapa completo y en equipos de cuatro núcleos. |
| 1 | Ciudad 3D, cámara y personaje | Dos mapas jugables | El grande tiene 28 zonas, 1.638 manzanas, dos islas, Circunvalación, tres autopistas elevadas y un enlace urbano en Lisandro de la Torre. | Extender la navegación de los NPC al anillo exterior y las vías altas. |
| 2 | Manejo de autos y motos | Avanzada | FAM01, DEP01, DEP01L y MOT01. Conductor y vehículo independientes, suspensión, agarre, frenada, derrape, equilibrio y transferencia de peso. | Ampliar la flota y validar las maniobras al límite del agarre en distintos pisos. |
| **3** | **Peatones, sensores y sendas** | En ajuste | Hasta 10.000 peatones con destinos, uso del ancho de la senda y desvíos ante obstáculos. | Validar esperas y cruces con filas de vehículos en más situaciones. |
| **4** | **Tránsito y conducción por IA** | En ajuste | Hasta 600 autos con decisiones individuales de prioridad, esquive, retroceso y regreso al carril. Registro con F8. | Reducir las esperas después de retroceder y los intentos de esquive que no llegan a arrancar. |
| **5** | **Colisiones, daños y caídas** | Avanzada en vehículos | Daños en carrocería, ruedas, motor, radiador, tanque, puertas, cristales y otras piezas. Reacción del torso al impacto y caída del motociclista con cuerpo articulado. | Completar lesiones localizadas, caídas de peatones y ocupantes sin cinturón. Medir impactos simultáneos con muchos vehículos. |
| **6** | **Rutinas, propietarios y horarios** | Perfiles iniciales | Las fichas muestran nombre, edad, residencia, ocupación y horario de referencia. La acción y el siguiente tramo se actualizan durante el viaje. El conductor figura como dueño provisional. | Vincular domicilio, trabajo, vehículo y horario. Simular la ida y la vuelta según el día y la hora, con entradas y salidas de edificios. |
| **7** | **Transporte público y servicios** | Red trazada | Seis líneas, terminales, paradas y predios de servicios. | Operar la flota, los trasbordos y los servicios. |
| 8 | Acción y helicóptero | Pendiente | Hay vistas de cámara preparadas para integrar con estas acciones. | Implementar las mecánicas de acción y el vuelo. |
| 9 | Animación, sonido, navegación e interfaz | Parcial | Animación de marcha, sonido opcional, minimapa con calles, tablero, fichas, ayuda, mapa y diagnóstico. | Integrar GPS con rutas, más animaciones, sonido ambiente, radio e indicadores de juego definitivos. |

### Qué se midió en la dev17

El DEP01 y el FAM01 completaron el trayecto desde Lisandro de la Torre hasta el trébol oeste, el retorno y la bajada a la avenida. El ensayo se hizo sin tránsito, con las colisiones del mapa y usando acelerador, volante y freno. Se verificaron seis conexiones a nivel de calle y 31.365 puntos de apoyo sobre la red de autopistas. Los NPC siguen circulando por la red urbana a nivel.

### Pruebas anteriores de la dev16

Con el DEP01 se recorrieron 500 m por el puente elevado y 500 m por la avenida inferior. La prueba incluyó subir, reparar con X y bajar en cada nivel. También se condujo por los cuatro accesos desde la calle y por las 16 ramas de los tréboles. El ensayo de las ramas usó un conductor de prueba y las colisiones de las vías altas, sin tránsito ni edificios. En 30.228 puntos se verificó el apoyo de las ruedas mediante consultas físicas a la calzada.

### Referencia de IA y rendimiento de la dev15

En una simulación de 75 s del mapa grande con 600 autos y 10.000 peatones se registraron 2.663 cruces de vehículos y 7.082 de peatones, sin choques ni cruces en rojo en esa ejecución. La espera máxima fue de 45,68 s. La semilla fue 381119.

En diez escenas de la senda norte del mapa pequeño, 52 maniobras empezaron antes de 3 s y otros 19 intentos terminaron sin movimiento. El [plan de IA](https://sebacv86.github.io/GBAGPT/plan-ia.html?v=0.4.75-dev17) detalla el estado de cada sistema.

### Aceleración y frenado a fondo · referencia de la 0.4.56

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
| M o Tab | Abrir el mapa y marcar un destino. En el mapa grande podés mostrar los recorridos de colectivos. |
| F8 | Guardar un registro del tránsito durante la partida o abrirlo desde el inicio |
| F3 | Mostrar u ocultar los datos para capturas |
| Esc y H | Abrir el menú y consultar los controles |

Podés elegir entre 0, 100, 300 y 600 autos de tránsito y entre 0, 2.500, 5.000 y 10.000 peatones. Tu vehículo se cuenta aparte. El conductor y el vehículo conservan cuerpos independientes. Si al usar X hay que moverlos para despejar un obstáculo, el vehículo se detiene en un lugar libre cercano.

Necesitás una computadora con WebGL 2, teclado y mouse. También podés usar un mando con distribución estándar. En **H** encontrás los controles y la opción de vibración. Para jugar sin conexión, descargá `index.html` de este repositorio y abrilo en el navegador.
