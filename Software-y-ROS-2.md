# Software y ROS 2

Esta página describe el software de RobertUN: el cómputo a bordo con la Jetson Orin Nano, la percepción con la cámara ZED 2i y sus pruebas de campo, las pruebas con YOLOv11, y la simulación con aprendizaje por refuerzo en Isaac Sim. La percepción está integrada y probada en terreno real, y la navegación está validada en simulación; falta integrar el control de las ruedas en ROS 2 y probar el rover completo.

## Cómputo a bordo: Jetson Orin Nano

- NVIDIA Jetson Orin Nano con ROS 2.
- La Jetson es el maestro del bus CAN de las ruedas, con su controlador CAN interno y un transceptor SN65HVD230 (ver [Firmware y bus CAN](Firmware-y-bus-CAN)).
- En una prueba de 10 minutos al aire libre, alimentada con batería, la temperatura de la Jetson pasó de 54 °C a 63 °C, sin reducción de rendimiento.
- [pendiente: versión de JetPack y distribución de ROS 2]
- [pendiente: paquetes ROS 2 del rover (control de ruedas por CAN, navegación) en el repositorio]

## Cámara ZED 2i y ROS 2

La cámara estéreo ZED 2i funciona en la Jetson Orin Nano con el ZED SDK y el paquete oficial de ROS 2, [`zed-ros2-wrapper`](https://github.com/stereolabs/zed-ros2-wrapper).

- [pendiente: versión del ZED SDK y parámetros de configuración de la cámara]

## Pruebas de campo de la percepción

Antes de montar la cámara en el rover, el sistema de percepción completo (ZED 2i y Jetson Orin Nano) se probó al aire libre en dos sesiones, el 22 y el 24 de agosto de 2026. Se movió primero en un carro empujado a mano y luego cargado por una persona. Se grabaron unas 36 corridas de video estéreo y datos inerciales, que se analizaron después reproduciéndolas con el software de la cámara; así cada resultado se puede repetir.

| Prueba | Resultado |
| --- | --- |
| Deriva de la odometría visual-inercial, 5 vueltas de unos 154 m al aire libre | Entre 3,6 % y 6,3 % de la distancia recorrida (media cercana a 5 %) |
| Deriva en interiores | 1,6 % y 1,9 % en dos sesiones |
| Rectas medidas con cinta (36 m recorridos) | Error al volver al inicio menor a 1 m (2,1 % a 3,1 %) |
| Seguimiento de posición | Sin pérdidas en ninguna corrida, incluida una de 74 m sobre el terreno más irregular |
| Profundidad válida con el sol detrás, a la sombra y de frente al sol | 99,8 %, 98,6 % y 95,5 %. Los huecos quedan en el cielo y los reflejos, no en el suelo |
| Profundidad en terreno irregular | 93,8 % válida, con una fluctuación de ±3,7 cm entre cuadros |
| Altura aparente del suelo | El 99 % de los puntos sobre pasto queda bajo 3,3 cm, y sobre pavimento bajo 0,7 cm. El umbral de 10 cm para considerar un obstáculo queda validado con un margen de 3 veces |
| Detección de personas | Desde 1,2 hasta 17 m con confianza de 70 % a 92 %. Con la cámara quieta, desde unos 15 m y con pocos cambios de identidad |
| Clasificación del terreno (red SegFormer-B0, sin entrenamiento adicional) | Clase de suelo correcta en las 7 grabaciones: pavimento, tierra y pasto |

Las capacidades de percepción que supone el diseño del rover quedaron probadas en terreno real: posición sin GPS, profundidad bajo el sol y detección de obstáculos sobre suelo natural. Quedan dos mejoras abiertas: calibrar la escala absoluta de la odometría y estabilizar la identidad de las personas cuando la cámara se mueve.

Los informes de las pruebas de campo están en [`fotos/`](https://github.com/namontoy/RobertUN/tree/informe-final-63611/fotos) como archivos HTML (`Rover-Field-Day-001(1).html` y `Rover-Field-Trials(1).html`). GitHub no los muestra: hay que descargarlos y abrirlos en un navegador.

## Detección de objetos con YOLOv11

Se hicieron pruebas exploratorias de detección de objetos con YOLOv11 en la Jetson. La red para reconocer tipos de vegetación, prevista en el objetivo 4, no se entrenó: el trabajo de visión se dedicó primero a percibir obstáculos, porque un rover que no puede evitar un obstáculo no puede llegar a una planta. La cámara, la Jetson y la cadena de datos en ROS 2 ya están integradas, así que esa red queda como siguiente paso sin necesidad de nuevo hardware.

- [pendiente: resultados y código de las pruebas con YOLOv11]

## Simulación en Isaac Sim

El modelo completo del rover se simula en NVIDIA Isaac Sim, en un computador dedicado comprado con el proyecto (entregado el 27 de diciembre de 2025).

![Modelo del rover en Isaac Sim sobre terreno de bloques escalonados](images/isaac-sim-bloques.png)

![Vista lateral del modelo del rover en Isaac Sim](images/isaac-sim-lateral.png)

- [pendiente: versión de Isaac Sim y especificaciones del computador de simulación]
- [pendiente: modelo del rover para Isaac Sim (USD/URDF) en el repositorio]

## Aprendizaje por refuerzo

Con aprendizaje por refuerzo, el rover simulado aprendió a sortear obstáculos de 20 cm. Los 30 cm previstos no se alcanzan: el torque de los motores de tracción actuales no basta para subir esa altura. Esta técnica no estaba en la propuesta y es un aporte adicional del proyecto.

El entrenamiento expone el modelo del rover a terrenos escalonados e irregulares, y corre varias instancias del rover en paralelo para acelerar el aprendizaje.

![Entrenamiento sobre terreno irregular; los puntos rojos muestrean el terreno bajo el rover](images/isaac-sim-terreno-irregular.png)

![Varias instancias del rover entrenando en paralelo](images/isaac-sim-paralelo.png)

- [pendiente: algoritmo, función de recompensa y código del entrenamiento]

## Guías de configuración

- [Guía de la Jetson Nano](Jetson-Nano), de Jose Molina (en inglés). Trata de la Jetson Nano, un modelo anterior a la Orin Nano.
- **Terminal serial:** [`software/Taller5-Terminal`](https://github.com/namontoy/RobertUN/tree/informe-final-63611/software), un submódulo con una terminal serial de escritorio (PyQt6) para ver lo que envía un microcontrolador en texto, hexadecimal y decimal, y graficar sus datos.
- [pendiente: guía de configuración de la Jetson Orin Nano con la ZED 2i y ROS 2]
