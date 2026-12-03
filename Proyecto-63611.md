# Proyecto 63611

Esta página resume el proyecto de investigación 63611 que financió RobertUN: sus datos administrativos, objetivos, cronograma real, productos, el cumplimiento de cada compromiso frente a la propuesta y el equipo. El proyecto terminó el 5 de diciembre de 2026, con los productos mínimos cubiertos y los cuatro objetivos específicos en avance parcial.

## Datos del proyecto

| Campo | Valor |
| --- | --- |
| Nombre | Desarrollo de Rover Agrícola con Visión Artificial (I.A.) – (RobertUN) |
| Código Hermes | 63611 |
| Código QUIPU | 203010046259 |
| Convocatoria | Convocatoria Nacional de proyectos de investigación, creación artística e innovación 2024 – Proyecto componente 607-C2, VRI |
| Tipología | Investigación experimental |
| Director | Nerio Andrés Montoya Giraldo – Departamento de Física, Facultad de Ciencias, Sede Medellín |
| Grupo de investigación | Instrumentación Científica e Industrial (COL0037917) |
| Semillero | Electrónica avanzada e Instrumentación aero-espacial (Hermes 3481) |
| Financiación | $50.000.000 VRI en efectivo + $17.014.272 de dedicación docente = $67.014.272 |
| Duración aprobada | 12 meses |
| Periodo de ejecución | 5 de junio de 2025 a 5 de diciembre de 2026, con una prórroga de seis meses aprobada el 11 de febrero de 2026 |

## Objetivos

**Objetivo general:** [pendiente: texto del objetivo general según la propuesta]. Según el informe final, pide un sistema de visión que identifique problemas en cultivos o sirva de apoyo para otras tareas. El objetivo general no se modificó durante la ejecución.

**Objetivos específicos:**

1. Brazo manipulador modular → [Brazo manipulador](Brazo-manipulador)
2. Sensores ambientales → [Sensores ambientales](Sensores-ambientales)
3. Plataforma rocker-bogie controlada por ROS, capaz de superar obstáculos de 30 cm → [Mecánica](Mecanica), [Electrónica y potencia](Electronica-y-potencia), [Firmware y bus CAN](Firmware-y-bus-CAN)
4. Visión artificial para reconocer vegetación → [Software y ROS 2](Software-y-ROS-2)

## Cronograma

El trabajo con el hardware definitivo comenzó a mediados de enero de 2026, siete meses después de la fecha de inicio, porque la compra del computador para simulación tardó de agosto a diciembre de 2025. Por eso el proyecto se prorrogó seis meses.

| Fecha | Hito |
| --- | --- |
| Noviembre de 2024 | El proyecto se selecciona en la convocatoria |
| Mayo de 2025 | Antes del inicio formal: el primer prototipo, impreso en 3D, se presenta en la Odyssey Competition (Planetario de Medellín) y se prueba en el desierto de la Tatacoa |
| 5 de junio de 2025 | Fecha de inicio según el acta (firmada el 11 de junio de 2025, Resolución 660 de la Facultad de Ciencias) |
| Agosto de 2025 | Solicitud de compra del computador para simulación y entrenamiento |
| 20 al 24 de octubre de 2025 | Dos trabajos presentados en el VIII CNIF, Popayán |
| 10 de diciembre de 2025 | Estudio de esfuerzos del ensamble de rueda en Fusion 360 |
| 27 de diciembre de 2025 | Se entrega el computador |
| Enero de 2026 | Comienza el trabajo con el computador y llegan la cámara ZED 2i, la Jetson Orin Nano y el aluminio para la estructura |
| 11 de febrero de 2026 | Se aprueba la prórroga hasta el 5 de diciembre de 2026 |
| Mayo de 2026 | Se solicita vincular dos estudiantes auxiliares por cinco meses |
| 5 de diciembre de 2026 | Fin del proyecto |

## Productos

| Producto comprometido | Estado | Evidencia |
| --- | --- | --- |
| Trabajo de grado | Superado (2 de 1) | Emir Andrés Pérez Flórez (sensado de corriente) y Manuel Santiago Martínez Hurtado (brazo de 5 GDL), Ingeniería Física, 2025 |
| Evento académico | Cumplido | Ponencia oral IO36 y póster 19P\_I, VIII Congreso Nacional de Ingeniería Física, Popayán, octubre de 2025 |
| Página web | En actualización | Esta wiki |

Los títulos, autores y la divulgación adicional (Odyssey Competition y Tatacoa) están en [Publicaciones y divulgación](Publicaciones-y-divulgacion).

## Cumplimiento de los compromisos

### Objetivo 1 – Brazo manipulador modular: parcial

| Medio de verificación | Estado |
| --- | --- |
| Diseños del brazo | Cumplido (CAD en Fusion 360 y modelo URDF) |
| Simulación de comportamiento | Cumplido (RViz y MoveIt 2) |
| Simulación por elementos finitos | No realizado |
| Hardware funcional | Cumplido (prototipo impreso y controlado) |
| Instalación y desinstalación en el rover | No realizado: el brazo quedó como equipo independiente, con diseño modular |

### Objetivo 2 – Sensores ambientales: parcial bajo

| Medio de verificación | Estado |
| --- | --- |
| PCB con los sensores | No alcanzado: montaje en protoboard |
| Cubierta para trabajo a la intemperie | No alcanzado |
| Datos continuos, almacenados y contrastados con una medición independiente | No alcanzado |

Con el tiempo efectivo reducido, el equipo dio prioridad a la plataforma, la potencia y la navegación, sin las cuales el rover no puede llevar ningún sensor al campo.

### Objetivo 3 – Plataforma rocker-bogie controlada por ROS: parcial alto

| Medio de verificación | Estado |
| --- | --- |
| Hardware de la plataforma | Construido; falta la prueba integral |
| Planos de diseño | Cumplido: modelo completo en Fusion 360; planos en el repositorio |
| Estudios de esfuerzos | Cumplido: ensamble de rueda y piezas del chasis en Fusion 360 |
| Control por ROS | Parcial: ROS 2 en la Jetson y bus CAN probado; integración completa en curso |
| Obstáculos de 30 cm | 20 cm en simulación, limitado por el torque de los motores |

### Objetivo 4 – Visión artificial: parcial bajo, se cambió la prioridad

La red para reconocer tipos de vegetación no se entrenó. El trabajo de visión se dedicó a percibir obstáculos con la cámara ZED 2i y a probar la detección de objetos con YOLOv11 en la Jetson: un rover que no puede evitar un obstáculo no puede llegar a una planta. La red de terreno de la ZED ya distingue el pasto del pavimento y la tierra sin entrenamiento adicional, así que este medio de verificación se cumple solo en parte.

Lo que falta en cada objetivo está en [Trabajo futuro](Trabajo-futuro).

## Equipo

- **Director:** Nerio Andrés Montoya Giraldo, Departamento de Física, Facultad de Ciencias, Sede Medellín.
- **Estudiantes de Ingeniería Física que han participado:**
  - Manuel Santiago Martínez Hurtado – brazo manipulador (trabajo de grado, 2025)
  - Emir Andrés Pérez Flórez – sensado de corriente (trabajo de grado, 2025)
  - Alejandro Guarín Valderrama – control del rover con ROS (trabajo de grado previo al desembolso, base del proyecto)
  - Jhony Steven Aristizábal Serna – estudiante auxiliar, 2026
  - Alexander Bustos Betancur – estudiante auxiliar, 2026
  - Emmanuel Angel
  - Marco Antonio Beltrán Pérez
  - Jose Aldair Molina – cómputo a bordo y visión: [guía de configuración de la Jetson Nano](Jetson-Nano) (2025) y pruebas preliminares de percepción con YOLO11 en ROS 2 (2026)
  - Luis Alejandro Otalvaro – colaboró en el desarrollo del sistema; autor de los planos de los perfiles y piezas del rocker-bogie

  Los dos estudiantes auxiliares, vinculados cinco meses en 2026, se encargaron de simular el rover en Isaac Sim y entrenar una red para la navegación autónoma, y de diseñar, analizar por elementos finitos y fabricar la suspensión rocker-bogie. [pendiente: qué tarea hizo cada uno]
- **Docente colaborador:** profesor Brayan Patiño-Jurado, apoyo en el análisis de esfuerzos.
