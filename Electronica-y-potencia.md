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
| Conectores de salida Molex SL de 2 pines (`OUT1` a `OUT6`) | 6 |
| Conectores JST-XH de 2 pines (`J1` a `J6`), uno en serie entre cada fusible y su salida | 6 |
| MOSFET de canal P NDP6020P | 6 |
| Transistores 2N3904 | 6 |
| LED | 12 |
| Registro de desplazamiento 74HC595 | 1 |
| Buffer 74HC125 | 1 |
| Regulador LM7805 | 1 |
| Tarjeta WeAct STM32F446 (módulo) | 1 |
| Conectores Molex SL de 2 pines de señales (`J_CS_BATT2`, `J_CS_BATT3`, `I2C1`, `USART1`) | 4 |
| Conectores XT60 (`BATT1` a `BATT4`, `BATT1J1`, `BATT2J1` y `MS1`) | 7 |
| Zócalos para sensores de corriente ACS712 | 3 |

Las salidas usan conectores Molex SL porque aceptan cable de mayor calibre que los JST-XH.

**Funcionamiento**, según el esquemático (la PDB todavía no tiene firmware en el repositorio):

- La batería entra por conectores XT60.
- Cada rama tiene un MOSFET de canal P NDP6020P en el lado positivo. Lo activa un transistor 2N3904 y la protege un fusible.
- La tarjeta STM32F446 controla las seis ramas por SPI, a través del buffer 74HC125 y del registro de desplazamiento 74HC595.
- El STM32F446 mide con su ADC el voltaje de las líneas de batería y tiene zócalos para tres sensores de corriente ACS712.
- La placa tiene conectores I2C y USART, y un regulador LM7805 de 5 V.
- El presupuesto previsto es de unos 3–4 A por rama. El valor de los fusibles se fija cuando se mida la corriente real de los motores.

- [pendiente: valor nominal de los fusibles]
- [pendiente: rango de voltaje de la entrada de batería]
- [pendiente: función de los conectores JST-XH en serie con cada salida]

## Placa de control del módulo de rueda

Las seis ruedas usan la misma placa. Las dos ruedas centrales no giran, así que no llevan el motor de dirección NEMA 17 ni su driver MKS SERVO42C.

- **Microcontrolador:** tarjeta WeAct STM32F446 (STM32F446RE), montada como módulo.
- **Alimentación:** la placa recibe el voltaje de la batería (VBAT) por un conector XT60 y un interruptor basculante. Dos módulos reductores DC/DC (YKS MC00100) generan 12 V y 3,3 V a partir de VBAT.
- **Comunicación:** bus CAN a 250 kbit/s con los demás nodos; el motor de dirección se gobierna por UART.
- **Identidad del nodo:** un interruptor DIP de 4 posiciones (ver [Firmware y bus CAN](Firmware-y-bus-CAN)).
- **Terminación del bus:** la placa tiene un lugar para una resistencia de 120 Ω (`R4`) entre CANL y CANH. Se suelda solo en los dos nodos de los extremos del bus.

Conectores, según el [esquemático](https://github.com/namontoy/RobertUN/blob/informe-final-63611/hardware/WheelModule/WheelModule_esquematico.pdf):

| Referencia | Tipo | Función |
| --- | --- | --- |
| `J1` | XT60 | Entrada de batería |
| `SW1` | Interruptor basculante RF1-1A-DC-2-R-1 | Encendido de la placa |
| `J2` | JST-XH de 6 pines | Driver de dirección MKS SERVO42C (alimentación y UART) |
| `J3`, `J4` | JST-XH de 3 pines | Entrada y salida del bus CAN (CANL, CANH, GND) |
| `J5` | JST-XH de 2 pines | Alimentación del encoder |
| `J6` | JST-XH de 2 pines | Canales A y B del encoder |
| `J7` | JST-XH de 2 pines | Salida al motor de tracción |
| `U2` | Zócalo de 6 pines | Módulo transceptor CAN SN65HVD230 |
| `U3`, `U3.1` | Zócalos de 7 pines | Módulo del puente H DRV8874 del motor de tracción |
| `U4`, `U5` | Módulos YKS MC00100 | Reductores DC/DC de 12 V y 3,3 V |
| `SW2` | DIP de 4 posiciones TE 2461924-1 | Identidad del nodo |

## Sensado de corriente

El trabajo de grado de Emir Andrés Pérez Flórez (Ingeniería Física, 2025), *Sistema de censado de corriente múltiple para optimización de carga y toma de decisiones de un robot tipo Rover de exploración*, aportó un módulo que mide la corriente de 16 cargas con un solo sensor.

- El microcontrolador conmuta qué rama pasa por la resistencia shunt, de modo que el rover puede detectar sobrecorrientes o componentes en falla y apagarlos.
- Componentes: amplificador TSC2021, STM32F103, registros de desplazamiento 74HC595, optoacopladores PC817 y MOSFET 2N7000.
- Se fabricó la placa y se calibró con una regresión lineal. Con cargas de 0,5 A y 1 A en dos canales a la vez, las lecturas oscilaron alrededor del valor real.
- El trabajo también se presentó como póster en el VIII CNIF (ver [Publicaciones y divulgación](Publicaciones-y-divulgacion)).
- [pendiente: enlace al trabajo de grado en el repositorio institucional]
- [pendiente: archivos de diseño de la placa de sensado de corriente]

## Conectores y cableado

Lo decidido en el diseño, aún sin montar en el rover:

- **Potencia:** distribución radial desde la PDB, ubicada cerca de la Jetson. La PDB es el punto común de tierra: allí se unen el negativo de la batería, los retornos de las seis ramas y la tierra de la Jetson.
- **Bus CAN:** una sola línea en cadena, en el orden rueda 1, rueda 2, rueda 3, Jetson, rueda 4, rueda 5, rueda 6. La Jetson queda en la mitad del bus, sin terminación.
- **Terminación:** dos resistencias de 120 Ω, una en cada nodo de los extremos, y ninguna en los demás.
  - Los módulos SN65HVD230 suelen traer una resistencia de 120 Ω ya soldada. En los nodos intermedios hay que retirarla.
  - Con todo apagado, la resistencia entre CANH y CANL debe medir unos 60 Ω. Con tres terminaciones mide unos 40 Ω y el bus deja de ser confiable.
  - Se mide cada vez que se agrega un nodo.
- **Calibres previstos:**
  - 16–18 AWG para las ramas de potencia, que se confirma al medir la corriente de los motores;
  - unos 24 AWG para el bus CAN (cable Cat-5/6).

Ver el diagrama en [Arquitectura del sistema](Arquitectura-del-sistema).

- [pendiente: diagrama de cableado completo con longitudes de cable]

## Reglas de seguridad eléctrica

- **Al desconectar:** retirar primero el positivo de la fuente principal.
- **Al conectar:** asegurar todas las conexiones de tierra antes de aplicar potencia.
- **XT60:** nunca conectar ni desconectar un conector XT60 con la rama energizada o con carga. El XT60 no tiene seguro: es una elección para la etapa de pruebas, y se prevé cambiarlo por un conector sellado con seguro antes de las pruebas en exteriores.
- **Depuración:** con la placa alimentada por su regulador, el ST-Link o el adaptador USB-serial no deben alimentarla. Hay que desactivar "power target" en el ST-Link y dejar sin conectar el pin de 5 V del adaptador.
- **Aislamiento USB:** cada dispositivo conectado por USB necesita su propio aislador USB para evitar lazos de tierra.
- **Bus CAN:** medir CANH–CANL, con todo apagado, cada vez que se agrega un nodo. Debe dar unos 60 Ω.
- [pendiente: reglas de carga y almacenamiento de la batería]

## Archivos de fabricación

Cada placa vigente trae el proyecto de KiCad 9 (`.kicad_pro`, `.kicad_sch`, `.kicad_pcb`), el esquemático en PDF y una carpeta `gerbers/` lista para enviar al fabricante:

- PDB v2.2: [`PDB_v2/gerbers/`](https://github.com/namontoy/RobertUN/tree/informe-final-63611/hardware/PDB_v2/gerbers)
- Módulo de rueda: [`WheelModule/gerbers/`](https://github.com/namontoy/RobertUN/tree/informe-final-63611/hardware/WheelModule/gerbers)

Algunos modelos 3D de los componentes apuntan a rutas locales: la vista 3D de KiCad puede salir incompleta, pero la fabricación no se afecta.

Referencias de fabricante que aparecen en los esquemáticos: TE 2461924-1 (DIP), Switch Components RF1-1A-DC-2-R-1 (interruptor), YKS MC00100 (reductores DC/DC), NDP6020P, 74HC595, 74HC125N y LM7805.

- [pendiente: lista de componentes (BOM) de cada placa con referencias de compra]

## Placa anterior: BoardRover2

[`BoardRover2/`](https://github.com/namontoy/RobertUN/tree/informe-final-63611/hardware/BoardRover2) es la versión anterior. Se conserva solo como referencia; no debe fabricarse.
