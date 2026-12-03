# Electrónica y potencia

Esta página describe las placas de circuito impreso de RobertUN (la distribución de potencia, el control de cada rueda y el sensado de corriente) y dónde están sus archivos de fabricación. La PDB v2.2 y la placa del módulo de rueda tienen diseño definitivo en KiCad 9 y estaban en fabricación en diciembre de 2026; aún no se han probado montadas en el rover.

| Carpeta | Placa | Capas | Estado |
| --- | --- | --- | --- |
| [`PDB_v2/`](https://github.com/namontoy/RobertUN/tree/informe-final-63611/hardware/PDB_v2) | Placa de distribución de potencia (PDB), versión 2.2 | 4 | Vigente, en fabricación |
| [`WheelModule/`](https://github.com/namontoy/RobertUN/tree/informe-final-63611/hardware/WheelModule) | Placa de control del módulo de rueda (una por rueda, seis en total) | 2 | Vigente, en fabricación |
| [`BoardRover2/`](https://github.com/namontoy/RobertUN/tree/informe-final-63611/hardware/BoardRover2) | Versión anterior | — | Obsoleta: no fabricar |

## Distribución de potencia: PDB v2.2

La potencia se distribuye de forma radial desde la PDB, con una rama protegida por fusible para cada nodo.

Componentes principales según el [esquemático](https://github.com/namontoy/RobertUN/blob/informe-final-63611/hardware/PDB_v2/PDB_ROVER2.2_esquematico.pdf):

| Componente | Cantidad |
| --- | --- |
| Fusibles SMD 1206 | 6 |
| Conectores de salida JST-XH de 2 pines | 6 |
| MOSFET de canal P NDP6020P | 6 |
| Transistores 2N3904 | 6 |
| LED | 12 |
| Registro de desplazamiento 74HC595 | 1 |
| Buffer 74HC125 | 1 |
| Regulador LM7805 | 1 |
| Tarjeta WeAct STM32F446 (módulo) | 1 |
| Conectores Molex SL de 2 pines (`J_CS_BATT` y `USART`) | 3 |

- [pendiente: valor nominal de los fusibles]
- [pendiente: conector y rango de voltaje de la entrada de batería]
- [pendiente: descripción del funcionamiento de la PDB (encendido de cada rama, función del STM32F446)]

## Placa de control del módulo de rueda

Las seis ruedas usan la misma placa. Las dos ruedas centrales no giran, así que no llevan el motor de dirección NEMA 17 ni su driver MKS SERVO42C.

- **Microcontrolador:** tarjeta WeAct STM32F446 (STM32F446RE), montada como módulo.
- **Alimentación:** cada placa tiene un regulador conmutado local de 12–13,5 V a 3,3 V.
- **Comunicación:** bus CAN a 250 kbit/s con los demás nodos; el motor de dirección se gobierna por UART.
- **Conectores** según el [esquemático](https://github.com/namontoy/RobertUN/blob/informe-final-63611/hardware/WheelModule/WheelModule_esquematico.pdf): uno XT60, JST-XH de 2, 3 y 6 pines, y zócalos de pines de 6 y 7 posiciones.
- **Identidad del nodo:** un interruptor DIP de 4 posiciones (ver [Firmware y bus CAN](Firmware-y-bus-CAN)).
- [pendiente: función de cada conector de la placa]

## Sensado de corriente

El trabajo de grado de Emir Andrés Pérez Flórez (Ingeniería Física, 2025), *Sistema de censado de corriente múltiple para optimización de carga y toma de decisiones de un robot tipo Rover de exploración*, aportó un módulo que mide la corriente de 16 cargas con un solo sensor.

- El microcontrolador conmuta qué rama pasa por la resistencia shunt, de modo que el rover puede detectar sobrecorrientes o componentes en falla y apagarlos.
- Componentes: amplificador TSC2021, STM32F103, registros de desplazamiento 74HC595, optoacopladores PC817 y MOSFET 2N7000.
- Se fabricó la placa y se calibró con una regresión lineal. Con cargas de 0,5 A y 1 A en dos canales a la vez, las lecturas oscilaron alrededor del valor real.
- El trabajo también se presentó como póster en el VIII CNIF (ver [Publicaciones y divulgación](Publicaciones-y-divulgacion)).
- [pendiente: enlace al trabajo de grado en el repositorio institucional]
- [pendiente: archivos de diseño de la placa de sensado de corriente]

## Conectores y cableado

- [pendiente: diagrama de cableado del rover (batería, PDB, nodos, Jetson)]
- [pendiente: calibre de los cables de potencia y de las ramas]
- [pendiente: cableado y terminación del bus CAN]

## Reglas de seguridad eléctrica

- [pendiente: reglas de seguridad para conectar, cargar y operar la batería y las placas]

## Archivos de fabricación

Cada placa vigente trae el proyecto de KiCad 9 (`.kicad_pro`, `.kicad_sch`, `.kicad_pcb`), el esquemático en PDF y una carpeta `gerbers/` lista para enviar al fabricante:

- PDB v2.2: [`PDB_v2/gerbers/`](https://github.com/namontoy/RobertUN/tree/informe-final-63611/hardware/PDB_v2/gerbers)
- Módulo de rueda: [`WheelModule/gerbers/`](https://github.com/namontoy/RobertUN/tree/informe-final-63611/hardware/WheelModule/gerbers)

Algunos modelos 3D de los componentes apuntan a rutas locales: la vista 3D de KiCad puede salir incompleta, pero la fabricación no se afecta.

- [pendiente: lista de componentes (BOM) de cada placa con referencias de compra]

## Placa anterior: BoardRover2

[`BoardRover2/`](https://github.com/namontoy/RobertUN/tree/informe-final-63611/hardware/BoardRover2) es la versión anterior. Se conserva solo como referencia; no debe fabricarse.
