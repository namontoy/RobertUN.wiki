# Sensores ambientales

Esta página describe el módulo de sensores ambientales del objetivo 2, pensado como un nodo más del bus CAN del rover. Es el objetivo con menor avance: funciona en protoboard con tres de sus cinco variables y aún no registra datos de forma continua.

## Diseño

- Nodo del bus CAN del rover, con un microcontrolador STM32, para medir cinco variables:
  - temperatura;
  - humedad relativa;
  - presión atmosférica;
  - radiación;
  - velocidad del viento.
- Las placas se diseñan en KiCad y se fabrican de forma externa, con el mismo flujo que ya usan la PDB y la placa de rueda (ver [Electrónica y potencia](Electronica-y-potencia)).
- [pendiente: referencia del microcontrolador STM32 del nodo]
- [pendiente: sensores elegidos para radiación y velocidad del viento]

## Estado actual

| Variable | Sensor | Estado |
| --- | --- | --- |
| Temperatura | DS18B20 | Funciona en protoboard |
| Humedad relativa | BME280 | Funciona en protoboard |
| Presión atmosférica | BME280 | Funciona en protoboard |
| Radiación | — | No integrado |
| Velocidad del viento | — | No integrado |

- [pendiente: foto del montaje en protoboard]
- [pendiente: código del nodo y mensajes CAN que publica]

## Estado frente a la propuesta

| Medio de verificación | Estado |
| --- | --- |
| PCB con los sensores | No alcanzado: montaje en protoboard |
| Cubierta para trabajo a la intemperie | No alcanzado |
| Datos continuos, almacenados y contrastados con una medición independiente | No alcanzado |

Con el tiempo efectivo reducido, el equipo dio prioridad a la plataforma, la potencia y la navegación, sin las cuales el rover no puede llevar ningún sensor al campo.

## Pendientes

- Cerrar el diseño de la placa en KiCad y fabricarla.
- Diseñar la cubierta para trabajo a la intemperie.
- Integrar los sensores de radiación y de velocidad del viento.
- Hacer una campaña de medición contra una estación de referencia.
