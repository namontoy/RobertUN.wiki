# Guía de replicación

Esta página da el orden para construir un RobertUN a partir del repositorio y enlaza a la página técnica de cada paso. La guía está incompleta: las placas, el firmware y los planos de la estructura están publicados, pero faltan la lista de materiales completa, los archivos CAD editables, el cableado y los paquetes ROS 2 del rover (ver [Trabajo futuro](Trabajo-futuro)).

## Antes de empezar

- **Qué se puede replicar hoy:** la estructura rocker-bogie (planos en PDF), las placas PDB v2.2 y del módulo de rueda (KiCad y Gerber), el firmware de los nodos de rueda y la percepción con la ZED 2i en la Jetson Orin Nano.
- **Qué no se ha probado:** el rover completo como un conjunto; el bus CAN solo se ha probado con dos nodos físicos.
- **Versión de referencia:** todos los enlaces a archivos apuntan a la etiqueta [`informe-final-63611`](https://github.com/namontoy/RobertUN/tree/informe-final-63611), el estado del repositorio al cierre del proyecto.
- **Lecciones del proyecto que conviene tener en cuenta:**
  - Una estructura impresa en 3D no soporta el peso de las baterías en uso real: el núcleo del primer prototipo falló, y la versión actual usa perfilería de aluminio.
  - Validar la navegación en Isaac Sim antes de las pruebas físicas permite avanzar sin arriesgar el hardware.
  - Un solo firmware con identidad por interruptor DIP simplifica la fabricación y el mantenimiento de los seis nodos.
  - Las placas se fabricaron en el exterior, con tiempos de entrega largos: conviene pedirlas al comienzo.

## 1. Compras

Consultar la [Lista de materiales](Lista-de-materiales). Los elementos principales son:

- Seis motores DC CQRobot 37D de 12 V con reductor 131:1 y encoder (tracción).
- Cuatro motores NEMA 17 con caja reductora y cuatro drivers MKS SERVO42C (dirección de las esquinas).
- Seis tarjetas WeAct STM32F446 Core Board (una por nodo de rueda).
- Una Jetson Orin Nano y una cámara ZED 2i.
- Perfilería y piezas de aluminio, tubos de fibra de carbono y el material de las llantas impresas con neumático de TPU.
- Un ST-Link/V2 para grabar el firmware y, para depurar el bus, un adaptador CANable.
- [pendiente: batería del rover y su cargador]

## 2. Estructura mecánica

1. Fabricar las piezas del rocker-bogie a partir de los [planos en PDF](https://github.com/namontoy/RobertUN/tree/informe-final-63611/hardware/Rocker-Boggie).
2. Fabricar las llantas impresas con neumático de TPU.
3. Ensamblar el chasis, la suspensión y los seis módulos de rueda.

Detalle en [Mecánica](Mecanica).

- [pendiente: secuencia de ensamble con fotos o planos de conjunto]

## 3. Placas de circuito impreso

1. Enviar al fabricante las carpetas `gerbers/` de la [PDB v2.2](https://github.com/namontoy/RobertUN/tree/informe-final-63611/hardware/PDB_v2/gerbers) (una placa) y del [módulo de rueda](https://github.com/namontoy/RobertUN/tree/informe-final-63611/hardware/WheelModule/gerbers) (seis placas).
2. Soldar los componentes siguiendo los esquemáticos en PDF de cada carpeta.
3. Las dos ruedas centrales usan la misma placa, pero no llevan el motor NEMA 17 ni su driver.
4. No fabricar `BoardRover2/`: es una versión obsoleta.

Detalle en [Electrónica y potencia](Electronica-y-potencia).

- [pendiente: procedimiento de prueba de cada placa antes de montarla]

## 4. Firmware de los nodos

1. Instalar STM32CubeCLT 1.22.0.
2. Compilar el proyecto [`RobertUN_ModuleNode`](https://github.com/namontoy/RobertUN/tree/informe-final-63611/firmware/projects/RobertUN_ModuleNode) con `cmake --preset Debug` y `cmake --build --preset Debug`.
3. Grabar la misma imagen en las seis tarjetas con el ST-Link/V2.
4. Ajustar el interruptor DIP de cada nodo: códigos 1 a 4 para las esquinas y 5 y 6 para las ruedas centrales.

Detalle en [Firmware y bus CAN](Firmware-y-bus-CAN).

## 5. Cómputo y software

1. Instalar ROS 2, el ZED SDK y `zed-ros2-wrapper` en la Jetson Orin Nano.
2. Conectar la ZED 2i a la Jetson y el controlador CAN de la Jetson al bus mediante un transceptor SN65HVD230.

Detalle en [Software y ROS 2](Software-y-ROS-2).

- [pendiente: guía de configuración de la Jetson Orin Nano con la ZED 2i y ROS 2]
- [pendiente: paquetes ROS 2 del rover]

## 6. Integración y pruebas

1. Conectar la batería a la PDB y cada rama de la PDB a su nodo.
2. Unir los seis nodos y la Jetson en el bus CAN a 250 kbit/s, en cadena.
3. Verificar el tráfico del bus con el adaptador CANable desde otro PC: cada nodo envía un mensaje HEARTBEAT periódico.
4. Probar cada rueda por separado antes de mover el rover completo.

- [pendiente: diagrama de cableado y terminación del bus CAN]
- [pendiente: procedimiento de prueba del rover completo]
