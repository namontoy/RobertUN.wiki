# Historial

Esta página cuenta cómo evolucionó RobertUN, desde el primer prototipo impreso en 3D hasta la versión actual de aluminio, con las fechas principales del proyecto 63611. La versión actual está ensamblada y en integración a diciembre de 2026.

## Línea de tiempo

| Fecha | Hito |
| --- | --- |
| Noviembre de 2024 | El proyecto 63611 se selecciona en la Convocatoria Nacional 2024 |
| Mayo de 2025 | El primer prototipo, con piezas impresas en 3D, se presenta en la Odyssey Competition (Planetario de Medellín) y se prueba en el desierto de la Tatacoa |
| 5 de junio de 2025 | Inicio formal del proyecto |
| Octubre de 2025 | Dos trabajos presentados en el VIII CNIF, Popayán |
| Noviembre de 2025 | Se crea el repositorio público del proyecto |
| 2025 | Se gradúan Emir Pérez y Manuel Martínez con trabajos de grado del proyecto |
| 10 de diciembre de 2025 | Estudio de esfuerzos del ensamble de rueda en Fusion 360 |
| Enero de 2026 | Llegan el computador para simulación, la cámara ZED 2i, la Jetson Orin Nano y el aluminio para la estructura |
| Agosto de 2026 | Pruebas de campo de la percepción con la ZED 2i y la Jetson Orin Nano |
| Septiembre de 2026 | Estudios de esfuerzos de las piezas del chasis |
| Octubre de 2026 | Se define el protocolo CAN de los nodos de rueda (CAN simple, identidad por DIP de 4 posiciones) |
| Diciembre de 2026 | Chasis ensamblado con sus seis ruedas; PDB v2.2 y placas de rueda en fabricación. Cierre del proyecto el 5 de diciembre |

Antes del desembolso, el trabajo de grado de Alejandro Guarín Valderrama sobre control del rover con ROS sirvió de base al proyecto. [pendiente: año del trabajo de grado de Alejandro Guarín Valderrama]

## Primer prototipo impreso en 3D

- Rover rocker-bogie de seis ruedas, con la caja central, los soportes de las ruedas y otras piezas impresas en 3D, y tubos metálicos en la suspensión (según las fotos de la Tatacoa).
- Se presentó al público en la Odyssey Competition – Robótica bajo las estrellas, en el Planetario de Medellín (Parque Explora), y recorrió terreno natural en el desierto de la Tatacoa, en el campamento Orión del programa Odyssey (mayo de 2025).
- **Lo que enseñó:** su núcleo impreso se dañó con el peso de las baterías. Una estructura impresa en 3D no soporta ese peso en uso real.
- [pendiente: electrónica y motores del primer prototipo]

![Primer prototipo sobre terreno de pasto y tierra en la Tatacoa](images/tatacoa-prototipo-terreno.jpeg)

*Primer prototipo en la Tatacoa, 28 de mayo de 2025. Más fotos en [Publicaciones y divulgación](Publicaciones-y-divulgacion#fotos-de-la-tatacoa).*

## Versión actual

A partir de esa lección, la versión actual cambió dos cosas:

- **Estructura:** perfilería y piezas mecanizadas de aluminio, con tubos de fibra de carbono en los brazos del rocker-bogie.
- **Dirección:** motores de dirección más potentes (NEMA 17 con caja reductora y driver MKS SERVO42C).

Además, la versión actual tiene potencia distribuida desde una PDB, control repartido en seis nodos STM32F446RE en un bus CAN, y una Jetson Orin Nano con ROS 2 y cámara ZED 2i.

![Chasis rocker-bogie ensamblado, vista en perspectiva](images/rover-chasis-perspectiva.jpeg)

Detalle en [Mecánica](Mecanica), [Electrónica y potencia](Electronica-y-potencia) y [Arquitectura del sistema](Arquitectura-del-sistema).
