# Brazo manipulador

Esta página resume el brazo manipulador de 5 grados de libertad del objetivo 1, desarrollado como trabajo de grado de Manuel Santiago Martínez Hurtado. El brazo está construido y controlado con ROS 2 como equipo independiente; falta el análisis por elementos finitos y su montaje en el rover.

## Resumen

- Brazo de 5 grados de libertad, construido y controlado con ROS 2.
- Alcance: 50,55 cm.
- Carga útil teórica: 1,5 kg a 50 cm.
- Masa del brazo: 1,5 kg.
- [pendiente: foto del brazo construido]

## Diseño mecánico

La estructura se diseñó en Fusion 360 y se imprimió en 3D en PLA. Cada articulación tiene un reductor elegido para bajar peso en la parte alta y evitar juego mecánico:

| Articulación | Actuador | Reducción |
| --- | --- | --- |
| Base | Motor DC con caja reductora | Cicloidal excéntrico 15:1 |
| Primera | Motor DC de 6 rpm (reductor interno 1000:1) | Planetario 16:1 |
| Segunda | Motor DC con caja reductora | Engranajes 2:1 + correa dentada 4:1 = 8:1 |
| Tercera | Servomotor Dynamixel AX-12A | Propia del servo (300° de giro) |
| Pinza | Servomotor Dynamixel AX-12A | Engranajes de la pinza |

## Electrónica y control

- **Microcontrolador:** STM32F407 con FreeRTOS, que ejecuta tres tareas:
  - lectura de los encoders magnéticos AS5600 (12 bits) por I2C;
  - control PD por articulación, con salida PWM a drivers L298N;
  - comunicación con ROS 2 a través de micro-ROS.
- **Planificación:** MoveIt 2 planifica las trayectorias y `ros2_control` las envía al microcontrolador.
- **Modelo:** el mismo modelo URDF se usó en simulación (RViz) y en el hardware.

## Resultados

- Control estable de cada articulación con resolución menor a 1° y ejecución fluida de trayectorias desde MoveIt 2.
- La articulación más cargada sostuvo 5,5 kg a 30 cm, equivalente a unos 1,5 kg a 50 cm en la punta.
- Consumo en reposo: 2,2 W, porque los motores con reductor son autobloqueantes.
- Con peso en la punta, la correa perdió tensión: hace falta un tensor.

## Estado frente a la propuesta

| Medio de verificación | Estado |
| --- | --- |
| Diseños del brazo | Cumplido (CAD en Fusion 360 y modelo URDF) |
| Simulación de comportamiento | Cumplido (RViz y MoveIt 2) |
| Simulación por elementos finitos | No realizado |
| Hardware funcional | Cumplido (prototipo impreso y controlado) |
| Instalación y desinstalación en el rover | No realizado: el brazo quedó como equipo independiente, con diseño modular |

## Pendientes

- Análisis por elementos finitos de las piezas más cargadas.
- Tensor de la correa.
- Interfaz mecánica y eléctrica para montarlo en el rover.
- Pruebas de carga en el sistema integrado.
- [pendiente: archivos CAD y STL del brazo en el repositorio]
- [pendiente: modelo URDF, firmware del STM32F407 y paquetes ROS 2 del brazo en el repositorio]

## Crédito y referencia

Trabajo de grado de **Manuel Santiago Martínez Hurtado**, *Desarrollo de un manipulador robótico de 5 grados de libertad controlado con ROS 2*, Ingeniería Física, Universidad Nacional de Colombia, Sede Medellín, 2025. Dirigido por Nerio Andrés Montoya Giraldo.

El trabajo de grado pertenece a su autor; esta página lo resume con crédito y no cambia su licencia. Manuel Martínez también presentó la ponencia oral IO36, *Rover autónomo para exploración y monitoreo agrícola*, en el VIII CNIF (ver [Publicaciones y divulgación](Publicaciones-y-divulgacion)).

- [pendiente: enlace al trabajo de grado en el repositorio institucional]
