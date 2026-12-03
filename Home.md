# RobertUN

Esta página presenta el rover agrícola RobertUN, el estado de sus objetivos al cierre del proyecto 63611 (diciembre de 2026), su financiación y sus licencias. La plataforma está construida y su navegación está validada en simulación; el rover completo aún no se ha probado como un conjunto.

![Chasis de RobertUN con la suspensión rocker-bogie](images/rover-chasis-perspectiva.jpeg)

## ¿Qué es RobertUN?

RobertUN es un rover de exploración agrícola con suspensión rocker-bogie y visión artificial, desarrollado en la Universidad Nacional de Colombia, Sede Medellín, por el semillero Electrónica avanzada e Instrumentación aero-espacial y el grupo Instrumentación Científica e Industrial.

Se organiza en tres capas (ver [Arquitectura del sistema](Arquitectura-del-sistema)):

- **Cómputo y percepción:** una Jetson Orin Nano con ROS 2 y una cámara estéreo ZED 2i.
- **Control de las ruedas:** seis nodos STM32F446RE en un bus CAN.
- **Potencia:** una placa central de distribución.

El proyecto se divide en subproyectos, cada uno con su página:

- Control de potencia → [Electrónica y potencia](Electronica-y-potencia)
- Diseño mecánico → [Mecánica](Mecanica)
- Visión artificial → [Software y ROS 2](Software-y-ROS-2)
- Brazo robótico → [Brazo manipulador](Brazo-manipulador)
- Sensores ambientales → [Sensores ambientales](Sensores-ambientales)
- Control y sensado de corriente → [Electrónica y potencia](Electronica-y-potencia#sensado-de-corriente)

## Estado actual

Los equipos llegaron en enero de 2026, siete meses después del inicio, por lo que el trabajo efectivo con el hardware definitivo fue de unos 11 meses.

| Compromiso | Estado | Evidencia principal |
| --- | --- | --- |
| Obj. 1 – Brazo manipulador modular | Parcial | Brazo de 5 GDL con ROS 2, simulado y construido; sin análisis por elementos finitos ni montaje en el rover |
| Obj. 2 – Sensores ambientales | Parcial bajo | Temperatura, humedad y presión funcionando en protoboard |
| Obj. 3 – Plataforma rocker-bogie con ROS, obstáculos de 30 cm | Parcial alto | Rover construido, análisis de esfuerzos y aprendizaje por refuerzo en Isaac Sim con obstáculos de 20 cm; los 30 cm no se alcanzan con el torque de los motores actuales |
| Obj. 4 – Visión artificial para reconocer vegetación | Parcial bajo; se cambió la prioridad | Pruebas de campo de la ZED 2i y pruebas exploratorias con YOLOv11; sin red de vegetación |
| Producto: trabajo de grado | Superado (2 de 1) | Trabajos de grado de Emir Pérez y Manuel Martínez |
| Producto: evento académico | Cumplido | Ponencia oral y póster, VIII CNIF, Popayán, octubre de 2025 |
| Producto: página web | En actualización | Esta wiki |

El detalle de cada compromiso está en [Proyecto 63611](Proyecto-63611). Lo que falta para que el rover pueda replicarse está en [Trabajo futuro](Trabajo-futuro).

## Financiación

Proyecto 63611 (código QUIPU 203010046259), financiado por la Convocatoria Nacional de proyectos de investigación, creación artística e innovación 2024 de la Vicerrectoría de Investigación (VRI), proyecto componente 607-C2.

- $50.000.000 de la VRI en efectivo y $17.014.272 de dedicación docente: $67.014.272 en total.
- Ejecución del 5 de junio de 2025 al 5 de diciembre de 2026, con una prórroga de seis meses.
- Director: Nerio Andrés Montoya Giraldo, Departamento de Física, Facultad de Ciencias, Sede Medellín.

## Enlaces rápidos

- **Repositorio:** [github.com/namontoy/RobertUN](https://github.com/namontoy/RobertUN)
- **Versión del informe final:** [etiqueta `informe-final-63611`](https://github.com/namontoy/RobertUN/tree/informe-final-63611). Los enlaces a archivos de esta wiki apuntan a esa versión.
- **Hardware (KiCad, Gerber, planos):** [`hardware/`](https://github.com/namontoy/RobertUN/tree/informe-final-63611/hardware)
- **Firmware de los nodos de rueda:** [`firmware/`](https://github.com/namontoy/RobertUN/tree/informe-final-63611/firmware)
- **Software:** [`software/`](https://github.com/namontoy/RobertUN/tree/informe-final-63611/software)
- **Replicar el rover:** [Guía de replicación](Guia-de-replicacion) y [Lista de materiales](Lista-de-materiales)

## Licencias

| Contenido | Licencia |
| --- | --- |
| Hardware: KiCad, Gerber, CAD y planos | [CERN-OHL-S v2](https://ohwr.org/cern_ohl_s_v2.txt) |
| Firmware y software | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| Documentación: esta wiki, fotos e informes | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es) |

- Los trabajos de grado pertenecen a sus autores: aquí se enlazan y se resumen con crédito, sin cambiar su licencia.
- El código generado por STM32CubeMX (HAL y drivers) conserva la licencia de STMicroelectronics.
- Las imágenes de terceros, como las de otros rovers, conservan la licencia de su autor y se citan con su fuente.
- `software/Taller5-Terminal` es un submódulo con su propia licencia MIT.
- Los componentes de Espressif en `firmware/projects/blink/managed_components/` conservan su propia licencia.
