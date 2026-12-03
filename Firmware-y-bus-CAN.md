# Firmware y bus CAN

Esta página describe el firmware de los nodos de rueda (STM32F446RE), cómo cada nodo obtiene su identidad, el protocolo del bus CAN y cómo compilar y flashear. El firmware es uno solo para los seis nodos; el bus se ha probado con dos nodos físicos y falta la prueba con los seis.

El código está en [`firmware/projects/RobertUN_ModuleNode/`](https://github.com/namontoy/RobertUN/tree/informe-final-63611/firmware/projects/RobertUN_ModuleNode).

## Nodos de rueda: STM32F446RE

- **Placa:** tarjeta WeAct STM32F446 Core Board con un STM32F446RET6 (no es una Nucleo). Tiene cristal HSE de 8 MHz y LSE de 32,768 kHz, sin depurador integrado.
- **Reloj:** HSE 8 MHz → PLL → SYSCLK de 180 MHz; APB1 = 45 MHz (alimenta el bxCAN) y APB2 = 90 MHz.
- **Un binario, seis placas:** la misma imagen se graba en los seis módulos (cuatro de esquina con dirección y dos centrales solo con tracción).

| Periférico | Pines | Velocidad | Uso |
| --- | --- | --- | --- |
| USART1 | PA9 TX / PA10 RX | 115200 8N1 | Consola de depuración (DMA) |
| CAN1 | PB9 TX / PB8 RX | 250 kbit/s | Bus del rover, con un transceptor SN65HVD230 propio en cada nodo |
| UART4 | PA0 TX / PA1 RX | 38400 8N1 | Driver de dirección MKS SERVO42C |

Módulos del firmware (en `Core/Src/`):

| Archivo | Función |
| --- | --- |
| `can_bus.c` | Arranque del CAN1, transmisión y recepción, contadores de error |
| `can_cmd.c` | Capa de comandos CAN del rover |
| `dipsw.c` | Identidad del módulo leída del interruptor DIP |
| `drive.c` | Control del puente H del motor de tracción (PWM en TIM4) |
| `encoder.c` | Encoder de cuadratura del motor de tracción (TIM2) |
| `velocity.c` | Control de velocidad de la rueda en lazo cerrado |
| `isense.c` | Medición y límite de la corriente del motor de tracción |
| `mks_servo.c` | Driver UART del MKS SERVO42C |
| `steer.c` | Dirección absoluta sobre los movimientos relativos del SERVO42C |
| `motion.c` | Protecciones de movimiento |
| `config.c` | Parámetros ajustables guardados en la flash |
| `console.c` | Intérprete de comandos de la consola serial |

## Identificación por interruptor DIP

Cada nodo lee al arrancar un interruptor DIP de 4 posiciones (pines PB12 a PB15), que da 16 combinaciones:

| Código DIP | Uso |
| --- | --- |
| 0 | Dirección de broadcast; un nodo con este código no transmite |
| 1 a 4 | Nodos de esquina (dirección y tracción) |
| 5 y 6 | Nodos centrales (solo tracción) |
| 7 a 14 | Reservados (expansión o banco de pruebas) |
| 15 | Interruptor no instalado; el nodo no transmite |

El comando STEER acepta ángulos de ±90° a la salida de la caja reductora.

- [pendiente: qué rueda del rover corresponde a cada código del 1 al 6]

## Motores y drivers

- **Tracción:** motor DC CQRobot 37D de 12 V con reductor 131:1 y encoder de cuadratura, gobernado por un puente H DRV8874 (módulo en un zócalo de la placa, en modo PWM a 20 kHz). Los primeros ensayos usaron un DRV8833; el firmware sirve para los dos. Según su hoja de datos gira a 76 rpm sin carga, con un torque de bloqueo extrapolado de unos 4,4 N·m a 5,5 A.
- **Dirección (solo esquinas):** motor NEMA 17 con caja reductora cicloidal 19:1 impresa en 3D y driver MKS SERVO42C por UART. Torque medido: unos 3,5 N·m continuos seguros y 5,57 N·m de bloqueo a 1550 mA.

## Protocolo CAN y CANopen

- **Capa física:** bus CAN a 250 kbit/s, en cadena. La Jetson Orin Nano es el maestro, con su controlador CAN interno y un transceptor SN65HVD230.
- **Protocolo:** el firmware implementa un conjunto de comandos sobre CAN simple (`can_cmd.c`). El identificador de cada trama es un tipo de mensaje más la dirección del nodo; la dirección 0 es broadcast y, a igual tipo, un identificador más bajo gana el arbitraje.

| Trama | Identificador | Sentido |
| --- | --- | --- |
| ESTOP (parada de emergencia) | 0x000 + dirección | Maestro → nodo |
| STOP | 0x010 + dirección | Maestro → nodo |
| ARM | 0x030 + dirección | Maestro → nodo |
| SPEED (velocidad) | 0x040 + nodo | Maestro → nodo |
| STEER (dirección, solo esquinas) | 0x050 + nodo | Maestro → nodo |
| LIMITS / RAMP | 0x060 / 0x070 + dirección | Maestro → nodo |
| CFG_REQ / CFG_RESP | 0x520 / 0x530 + nodo | Ambos |
| CMD_RESULT | 0x080 + nodo | Nodo → maestro |
| FAULT | 0x020 + nodo | Nodo → maestro |
| STATUS_DRIVE / STATUS_STEER | 0x100 / 0x110 + nodo | Nodo → maestro, periódico |
| HEARTBEAT | 0x500 + nodo | Nodo → maestro, periódico |

- **Integridad:** CRC-8 en ARM, SPEED, STEER, LIMITS, RAMP y CFG_REQ, y un contador de secuencia en ARM, SPEED, STEER, LIMITS y RAMP. ESTOP y STOP no se verifican: una parada siempre se ejecuta, aunque sea repetida.
- **Seguridad:** si no llegan comandos SPEED válidos durante el tiempo límite (1000 ms por defecto), el nodo pone la velocidad en cero y deja la rueda libre. Si el nodo entra en bus-off, actúa de inmediato como si el tiempo límite hubiera vencido.
- **CANopen:** se evaluó una interfaz CANopen y su especificación se conserva como referencia, pero en octubre de 2026 se eligió CAN simple.

## Herramientas

- STM32CubeMX (configuración de periféricos y generación de código).
- STM32CubeCLT 1.22.0 (CMake, Ninja y arm-none-eabi-gcc).
- VS Code con la extensión cortex-debug y un ST-Link/V2 externo.
- Un adaptador CANable V2.0 Pro, conectado desde otro PC, para monitorear el bus.

## Compilar y flashear

Compilar (desde la carpeta del proyecto):

```sh
export PATH=/opt/st/stm32cubeclt_1.22.0/CMake/bin:\
/opt/st/stm32cubeclt_1.22.0/Ninja/bin:\
/opt/st/stm32cubeclt_1.22.0/GNU-tools-for-STM32/bin:$PATH

cmake --preset Debug
cmake --build --preset Debug
```

El resultado es `build/Debug/RobertUN_ModuleNode.elf`.

Flashear y depurar: con un ST-Link/V2 conectado al SWD de la tarjeta WeAct, usar la configuración `Debug (ST-Link)` de `.vscode/launch.json`. El número de serie del ST-Link está fijo en ese archivo; hay que cambiarlo si se usa otra sonda.

Regenerar desde CubeMX: abrir `RobertUN_ModuleNode.ioc`. El código escrito a mano va en los bloques `USER CODE` y en la sección de fuentes de usuario del `CMakeLists.txt` principal; `cmake/stm32cubemx/CMakeLists.txt` se sobrescribe y no debe editarse.

## Documentación detallada

En [`firmware/projects/RobertUN_ModuleNode/docs/`](https://github.com/namontoy/RobertUN/tree/informe-final-63611/firmware/projects/RobertUN_ModuleNode/docs), en inglés:

- [`can_cmds.md`](https://github.com/namontoy/RobertUN/blob/informe-final-63611/firmware/projects/RobertUN_ModuleNode/docs/can_cmds.md): especificación completa del conjunto de comandos CAN.
- [`canopen_cmds.md`](https://github.com/namontoy/RobertUN/blob/informe-final-63611/firmware/projects/RobertUN_ModuleNode/docs/canopen_cmds.md): especificación CANopen evaluada (no seleccionada).
- [`firmware_map.md`](https://github.com/namontoy/RobertUN/blob/informe-final-63611/firmware/projects/RobertUN_ModuleNode/docs/firmware_map.md) y [`firmware_dataflow.md`](https://github.com/namontoy/RobertUN/blob/informe-final-63611/firmware/projects/RobertUN_ModuleNode/docs/firmware_dataflow.md): mapa y flujo de datos del firmware.
- `pin_connections.html`: conexiones de pines; GitHub no lo muestra, hay que descargarlo y abrirlo en un navegador.
