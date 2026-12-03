# Trabajo futuro

Esta página lista lo que falta para tener un RobertUN completo y replicable: las tareas técnicas que el proyecto 63611 deja abiertas a su cierre (diciembre de 2026) y la documentación que falta publicar. Cada tarea enlaza a la página donde está su estado actual.

## Tareas técnicas

Del informe final del proyecto, en orden de prioridad:

| # | Tarea | Estado actual | Página |
| --- | --- | --- | --- |
| 1 | Montar las placas PDB y de control de ruedas, probar el bus con los seis nodos y probar el rover completo | Placas en fabricación; bus probado con dos nodos físicos | [Electrónica y potencia](Electronica-y-potencia), [Firmware y bus CAN](Firmware-y-bus-CAN) |
| 2 | Integrar la dirección doble Ackermann y la navegación en ROS 2 sobre el hardware real | Navegación con evasión de obstáculos de 20 cm validada en Isaac Sim; control de dirección aún no integrado en ROS 2 | [Software y ROS 2](Software-y-ROS-2) |
| 3 | Aumentar el torque disponible para superar obstáculos de 30 cm | 20 cm en simulación; el torque de los motores de tracción actuales no alcanza para 30 cm | [Mecánica](Mecanica) |
| 4 | Entrenar la red neuronal para reconocer vegetación con la ZED 2i y la Jetson ya integradas | Percepción de obstáculos probada en campo | [Software y ROS 2](Software-y-ROS-2) |
| 5 | Terminar la placa de sensores ambientales, su cubierta y una campaña de medición | Prototipo en protoboard | [Sensores ambientales](Sensores-ambientales) |
| 6 | Montar el brazo en el rover y añadir el tensor de la correa | Brazo de 5 grados de libertad construido y controlado con ROS 2, aún no montado en el rover | [Brazo manipulador](Brazo-manipulador) |

## Documentación que falta publicar

Para que la [Guía de replicación](Guia-de-replicacion) quede completa faltan, sobre todo:

- **Mecánica:** archivos CAD editables y STL, medidas principales, secuencia de ensamble.
- **Electrónica:** BOM de cada placa con referencias de compra, batería, diagrama de cableado, calibres, cableado y terminación del bus CAN.
- **Software:** versiones de JetPack, ROS 2 y ZED SDK; paquetes ROS 2 del rover; modelo del rover y código de aprendizaje por refuerzo en Isaac Sim.
- **Brazo y sensores:** CAD, URDF, firmware y código de cada módulo.

Cada dato faltante está marcado como `[pendiente: …]` en la página correspondiente de esta wiki.

## Cómo contribuir

[pendiente: forma de contribuir al proyecto (issues, pull requests o contacto con el grupo)]
