# Mecánica

Esta página describe la estructura mecánica de RobertUN: la suspensión rocker-bogie, la dirección, el módulo de rueda, los análisis de esfuerzos en Fusion 360 y los planos publicados. El chasis está ensamblado con sus seis ruedas y los módulos de dirección, todavía sin la electrónica final y sin prueba integral.

![Chasis rocker-bogie ensamblado, vista frontal](images/rover-chasis-frontal.jpeg)

## Descripción general

- Rover de seis ruedas con suspensión pasiva rocker-bogie, inspirado en los rovers Spirit y Opportunity.
- Diseño completo en Fusion 360.
- Masa del rover: 30 kg.
- Estructura de perfilería y piezas mecanizadas de aluminio, con tubos de fibra de carbono en los brazos del rocker-bogie.
- Montados a diciembre de 2026: estructura, llantas, motores, Jetson Orin Nano y cámara ZED 2i.

## Suspensión rocker-bogie

La suspensión es pasiva: cada lado tiene un balancín (rocker) unido al chasis y un bogie que lleva dos ruedas, de modo que las seis ruedas siguen el terreno sin actuadores.

![Balancín de la suspensión con rodamiento central y terminales de rótula](images/balancin-suspension.jpeg)

- [pendiente: dimensiones principales (distancia entre ejes, ancho de vía, altura libre al suelo)]
- [pendiente: mecanismo diferencial entre los dos balancines]

## Dirección doble Ackermann

- Dirección en las cuatro ruedas de las esquinas (doble Ackermann); las dos ruedas centrales no giran.
- Cada rueda de esquina tiene un motor NEMA 17 con una caja reductora cicloidal 19:1 impresa en 3D (eficiencia estimada del 50 al 65 %) y un driver MKS SERVO42C.
- Torque de dirección medido: unos 3,5 N·m continuos seguros y 5,57 N·m de bloqueo a 1550 mA.
- [pendiente: ángulo máximo de giro y radio de giro mínimo]

## Módulo de rueda

![Módulo de rueda desarmado: soporte de aluminio, motor de tracción y llanta impresa](images/modulo-rueda-desarmado.jpeg)

- Llanta impresa en 3D con neumático de TPU.
- Tracción: motor DC CQRobot 37D de 12 V con reductor 131:1. Según su hoja de datos gira a 76 rpm sin carga y su torque de bloqueo extrapolado es de 45 kg·cm (unos 4,4 N·m) a 5,5 A; el proyecto no contó con equipo para medirlo.
- [pendiente: diámetro y ancho de la llanta, parámetros de impresión]

![Plataforma de pruebas con ruedas y módulos de dirección durante el desarrollo](images/plataforma-pruebas.jpeg)

## Análisis de esfuerzos

### Ensamble de rueda (10 de diciembre de 2025)

Estudio de tensión estática en Fusion 360 del ensamble de rueda: rueda, soporte, motor de tracción y engranajes de dirección. Lo hizo el profesor Brayan Patiño-Jurado, docente colaborador del proyecto.

| Parámetro | Valor |
| --- | --- |
| Carga | 98 N vertical sobre la rueda más la gravedad (unos 10 kg, el doble de lo que soporta cada rueda del rover de 30 kg) |
| Malla | 771.105 elementos parabólicos, 1.212.107 nodos |
| Materiales | Aluminio 6061, aceros AISI 1015, 1022 y 1045, ABS y nailón con bisulfuro de molibdeno |
| Tensión de von Mises máxima | 176,6 MPa |
| Desplazamiento máximo | 3,5 mm |
| Factor de seguridad mínimo | 1,23, en una zona local |

En la mayor parte del ensamble el factor de seguridad supera 4.

![Tensión de von Mises en el ensamble de rueda, máximo 176,6 MPa](images/esfuerzos-rueda-von-mises.jpg)

![Factor de seguridad del ensamble de rueda: casi todo por encima de 4](images/esfuerzos-rueda-factor-seguridad.jpg)

### Piezas del chasis (25 a 29 de septiembre de 2026)

Las piezas del rocker-bogie se analizaron en su mayoría con una carga de 1000 N. Con 30 kg, cada lado del rover soporta unos 147 N, así que esa carga es casi siete veces la real.

| Pieza (fecha) | Material | Carga | Factor de seguridad mínimo | Von Mises máxima | Desplazamiento máximo |
| --- | --- | --- | --- | --- | --- |
| Eje del hombro v12 (25 sep.) | Acero AISI 1050 | 2 × 251 N + gravedad | 0,56, local | 372,9 MPa | 0,24 mm |
| Hombro izquierdo v3 (27 sep.) | Aluminio | 1000 N | Sin valores en el informe exportado | | |
| Codo izquierdo v4 (27 sep.) | Aluminio | 1000 N | 1,73 | 159,2 MPa | 0,13 mm |
| Unión en L de perfiles (27 sep.) | Aluminio 6061 | 1000 N | 2,29 | 119,9 MPa | 0,47 mm |
| Suspensión v43, cargas cruzadas (29 sep.) | Acero | 2 × 1000 N en sentidos opuestos | Sin valores en el informe exportado | | |
| Suspensión v44, cargas paralelas (29 sep.) | Acero | 2 × 1000 N | Zonas por debajo de 2 junto al rodamiento central y las articulaciones | | |

- Con casi siete veces la carga real, el codo y la unión en L mantienen factores mínimos de 1,7 y 2,3; en un análisis lineal equivalen a más de 10 bajo la carga real.
- El eje del hombro v12 mostró una zona local por encima del límite elástico con 2 × 251 N, unas 3,4 veces la carga de cada lado. Bajo la carga real su factor sería cercano a 1,9, y la pieza se rediseñó.
- Tres de los informes exportados no incluyen los valores numéricos de los resultados.

Los informes exportados de Fusion 360 están en [`fotos/`](https://github.com/namontoy/RobertUN/tree/informe-final-63611/fotos) como archivos HTML (`Estudios_Informe_*.html`, `Studies_Report_2026-09-27.html`). GitHub no los muestra: hay que descargarlos y abrirlos en un navegador.

## Planos y archivos CAD

- **Planos en PDF** de las piezas del rocker-bogie (brazo, hombro, eje del hombro, caja de rodamiento, conector de articulaciones y perfiles 2020V de 120, 200, 300 y 400 mm): [`hardware/Rocker-Boggie/`](https://github.com/namontoy/RobertUN/tree/informe-final-63611/hardware/Rocker-Boggie).
- [pendiente: archivos CAD editables del modelo de Fusion 360 (formato .f3d o STEP)]
- [pendiente: archivos STL de las piezas impresas (llantas y soportes)]

## Evolución desde el primer prototipo

El primer rover se imprimió en 3D por completo y se probó en el desierto de la Tatacoa en mayo de 2025. Su núcleo impreso se dañó con el peso de las baterías, así que la versión actual usa perfilería y piezas mecanizadas de aluminio, tubos de fibra de carbono en los brazos del rocker-bogie y motores de dirección más potentes. Ver [Historial](Historial).
