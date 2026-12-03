# Arquitectura del sistema

Esta página describe cómo se organiza RobertUN a bordo: cómputo y percepción, control de las ruedas por bus CAN, distribución de potencia, y el software y la simulación. La arquitectura está definida y sus partes funcionan por separado; las placas definitivas están en fabricación y el rover completo aún no se ha probado como un conjunto.

## Diagrama general

RobertUN se organiza en tres capas: cómputo y percepción en una Jetson Orin Nano, control de las ruedas repartido en seis nodos por un bus CAN, y potencia desde una placa central.

![Arquitectura de hardware a bordo de RobertUN](images/arquitectura-hardware.png)

## Cómputo y percepción

- **Computador a bordo:** NVIDIA Jetson Orin Nano con ROS 2.
- **Cámara:** estéreo ZED 2i, con el ZED SDK y el paquete oficial de ROS 2 (`zed-ros2-wrapper`).
- La Jetson recibe la cámara y gobierna el bus CAN como maestro.

Detalle en [Software y ROS 2](Software-y-ROS-2).

## Control de las ruedas: bus CAN

- **Nodos:** seis módulos con STM32F446RE, uno por rueda, unidos por un bus CAN a 250 kbit/s en cadena. La interfaz CAN se orienta a CANopen.
- **Un solo firmware** para los seis módulos: cada uno lee su identidad de un interruptor DIP de 4 posiciones al arrancar.
- **Tracción:** en cada rueda, un motor DC CQRobot 37D de 12 V con reductor 131:1.
- **Dirección:** en las cuatro ruedas de esquina, un motor NEMA 17 con caja reductora y un driver MKS SERVO42C por UART. Las dos ruedas centrales no giran y no llevan ese motor ni su driver; las seis usan la misma placa de control.
- **Maestro del bus:** la Jetson Orin Nano, con su controlador CAN interno y un transceptor SN65HVD230.
- **Monitoreo:** un adaptador CANable V2.0 Pro, conectado desde otro PC, sirve solo para observar y verificar el tráfico.
- **Otros nodos:** el módulo de sensores ambientales, hoy en prototipo, se conecta como un nodo más del bus. El brazo manipulador aún no está conectado al rover.

Una prueba física con dos nodos funcionó sin errores; falta la prueba con los seis. Detalle en [Firmware y bus CAN](Firmware-y-bus-CAN).

## Potencia

- **Distribución radial** desde una placa central (PDB), con una rama protegida por fusible para cada nodo.
- **Regulación local:** cada módulo de rueda tiene un regulador conmutado de 12–13,5 V a 3,3 V.
- **Sensado de corriente:** el trabajo de grado de Emir Andrés Pérez Flórez aportó un módulo que mide la corriente de 16 cargas con un solo sensor.
- **Placas:** la PDB y la placa de control de las ruedas tienen diseño definitivo en KiCad y estaban en fabricación en diciembre de 2026. Los archivos están en [`hardware/`](https://github.com/namontoy/RobertUN/tree/informe-final-63611/hardware).
- [pendiente: batería del rover (química, voltaje, capacidad) y diagrama de cableado]

Detalle en [Electrónica y potencia](Electronica-y-potencia).

## Software a bordo y simulación

- **A bordo:** ROS 2 en la Jetson, con el paquete de la ZED para la percepción.
- **Simulación:** modelo completo del rover en NVIDIA Isaac Sim, en un computador dedicado comprado con el proyecto. Con aprendizaje por refuerzo, el rover simulado aprendió a sortear obstáculos de 20 cm.
- **Repositorio:** código, firmware y archivos de diseño en [github.com/namontoy/RobertUN](https://github.com/namontoy/RobertUN).

Detalle en [Software y ROS 2](Software-y-ROS-2).
