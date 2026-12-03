# Lista de materiales

Esta página reúne los componentes principales de RobertUN con las cantidades que se deducen del diseño (seis ruedas, cuatro de ellas con dirección). Está incompleta: faltan las referencias de compra, los proveedores, los precios, la tornillería y la batería.

Las cantidades de la columna "Cant." son por rover. Donde no hay dato documentado se marca `[pendiente]`.

## Estructura mecánica

| Elemento | Cant. | Especificación | Fuente |
| --- | --- | --- | --- |
| Perfiles de aluminio 2020V | [pendiente: cantidad por longitud] | Longitudes de 120, 200, 300 y 400 mm | [Planos](https://github.com/namontoy/RobertUN/tree/informe-final-63611/hardware/Rocker-Boggie) |
| Piezas mecanizadas de aluminio (hombro, eje del hombro, caja de rodamiento, conector de articulaciones) | [pendiente] | Según planos | [Planos](https://github.com/namontoy/RobertUN/tree/informe-final-63611/hardware/Rocker-Boggie) |
| Tubos de fibra de carbono | [pendiente] | Brazos del rocker-bogie; [pendiente: diámetro y longitud] | [Mecánica](Mecanica) |
| Llantas impresas con neumático de TPU | 6 | [pendiente: diámetro, ancho y material del núcleo] | [Mecánica](Mecanica) |
| Rodamientos | [pendiente] | Rodamiento central del balancín; [pendiente: referencia] | [Mecánica](Mecanica) |
| Terminales de rótula | [pendiente] | Balancín de la suspensión | [Mecánica](Mecanica) |
| Tornillería | [pendiente] | [pendiente] | — |

## Motores y actuadores

| Elemento | Cant. | Especificación | Fuente |
| --- | --- | --- | --- |
| Motor DC CQRobot 37D | 6 | 12 V, reductor 131:1, con encoder; 76 rpm sin carga | [Mecánica](Mecanica#módulo-de-rueda) |
| Motor paso a paso NEMA 17 con caja reductora | 4 | Dirección de las ruedas de esquina; [pendiente: relación de la caja] | [Mecánica](Mecanica#dirección-doble-ackermann) |
| Driver MKS SERVO42C | 4 | Control por UART a 38400 baudios | [Firmware y bus CAN](Firmware-y-bus-CAN#motores-y-drivers) |

## Electrónica y placas

| Elemento | Cant. | Especificación | Fuente |
| --- | --- | --- | --- |
| Placa PDB v2.2 | 1 | 4 capas, KiCad 9 | [`PDB_v2/`](https://github.com/namontoy/RobertUN/tree/informe-final-63611/hardware/PDB_v2) |
| Placa del módulo de rueda | 6 | 2 capas, KiCad 9 | [`WheelModule/`](https://github.com/namontoy/RobertUN/tree/informe-final-63611/hardware/WheelModule) |
| Tarjeta WeAct STM32F446 Core Board (STM32F446RET6) | 7 | Seis en los nodos de rueda y una en la PDB | [Electrónica y potencia](Electronica-y-potencia) |
| Transceptor CAN SN65HVD230 | [pendiente] | Al menos uno para la Jetson; [pendiente: si cada nodo lleva el suyo] | [Firmware y bus CAN](Firmware-y-bus-CAN) |
| Interruptor DIP de 4 posiciones | 6 | Uno por nodo de rueda | [Firmware y bus CAN](Firmware-y-bus-CAN#identificación-por-interruptor-dip) |
| Componentes de cada placa | — | [pendiente: BOM de cada placa con referencias de compra] | Esquemáticos en PDF |
| Batería | [pendiente] | [pendiente: química, voltaje y capacidad] | — |
| Cables y conectores (XT60, JST-XH, Molex SL) | [pendiente] | [pendiente: calibres y longitudes] | [Electrónica y potencia](Electronica-y-potencia) |

## Cómputo y sensores

| Elemento | Cant. | Especificación | Fuente |
| --- | --- | --- | --- |
| NVIDIA Jetson Orin Nano | 1 | Computador a bordo con ROS 2 | [Software y ROS 2](Software-y-ROS-2) |
| Cámara estéreo ZED 2i | 1 | Conexión USB a la Jetson | [Software y ROS 2](Software-y-ROS-2) |
| Sensor DS18B20 | 1 | Temperatura (módulo de sensores ambientales, en prototipo) | [Sensores ambientales](Sensores-ambientales) |
| Sensor BME280 | 1 | Humedad y presión (módulo de sensores ambientales, en prototipo) | [Sensores ambientales](Sensores-ambientales) |

## Herramientas para el desarrollo

No van montadas en el rover.

| Elemento | Cant. | Uso |
| --- | --- | --- |
| ST-Link/V2 | 1 | Grabar y depurar el firmware de los nodos |
| Adaptador CANable V2.0 Pro | 1 | Monitorear el bus CAN desde otro PC |
| Computador para simulación | 1 | Isaac Sim y aprendizaje por refuerzo; [pendiente: especificaciones] |
