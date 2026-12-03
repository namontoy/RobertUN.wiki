# Guía de la Jetson Orin Nano con la ZED 2i y ROS 2

Esta guía resume, en orden, la instalación de una Jetson Orin Nano para RobertUN: sistema operativo, CUDA, ROS 2 Humble, el ZED SDK y el paquete `zed-ros2-wrapper`. Sale de la puesta en marcha de las Jetson del proyecto. Los problemas que aparecieron durante esa puesta en marcha están corregidos aquí, en el paso donde conviene evitarlos.

Versiones usadas en el rover: JetPack 6.2.2 (L4T R36.5.0), Ubuntu 22.04, CUDA 12.6, TensorRT 10.3, ROS 2 Humble, ZED SDK 5.2.2 y `zed-ros2-wrapper` 5.2.2. Ver [Software y ROS 2](Software-y-ROS-2).

## 0. Almacenamiento

- **Con un SSD NVMe M.2 real:** instalar el sistema directamente en él y saltar el paso 4.
- **Con un SSD SATA y un adaptador M.2 a SATA (por ejemplo, con el chip ASM1166):** no instalar el sistema en ese disco. La ranura M.2 de la Orin Nano espera un dispositivo NVMe; el adaptador presenta un controlador SATA (AHCI). SDK Manager permite elegirlo y empieza a escribir, pero falla a mitad del proceso con el mensaje «nvme unavailable». La solución es arrancar desde una tarjeta microSD y usar el SSD SATA como disco de datos en `/data` (paso 4).

Para la microSD: clase A2 o mejor, de 64 GB o más.

## 1. Instalar el sistema operativo

### 1a. Modo de recuperación

Con la placa apagada:

1. Poner un puente entre los pines 9 y 10 del conector de botones (*Button Header*).
2. Conectar el puerto USB-C de la Jetson al computador anfitrión.
3. Encender la Jetson. Entra en modo de recuperación sin mostrar nada en pantalla.
4. Comprobar en el anfitrión, antes de quitar el puente:
   ```bash
   lsusb | grep -i nvidia
   ```
   Debe aparecer `0955:7523 NVIDIA Corp. APX`. Si aparece `0955:7020`, la placa arrancó normalmente: apagarla, revisar el puente y repetir.

### 1b. Espacio en el anfitrión

SDK Manager descarga el BSP de L4T y el sistema de archivos; conviene tener más de 20 GB libres.

```bash
df -h /
```

### 1c. SDK Manager

```bash
sdkmanager
```

- **Target Hardware:** Jetson Orin Nano Developer Kit.
- **JetPack:** el que corresponde a la versión de L4T buscada. Para L4T R36.5 es JetPack 6.2.2. La etiqueta «6.5» que a veces se usa es la de L4T y no aparece en el menú.
- **Jetson SDK Components:** sin marcar. CUDA y TensorRT se instalan después con apt (paso 5), con versiones controladas.
- **Storage device:** la microSD, o el NVMe si lo hay. No el disco SATA.

Si al terminar la pantalla de instalación de componentes se queda esperando, se puede cancelar. Conectar monitor y teclado a la Jetson para confirmar que el sistema arrancó.

## 2. Configuración básica

Dar a la Jetson un nombre de equipo propio (las imágenes de JetPack suelen traer `ubuntu`), activar SSH y, si se trabaja en red con otros equipos, asignarle una IP fija. Los nombres, usuarios y direcciones dependen de cada red y no se documentan aquí.

## 3. Repositorio `jammy-updates` antes de instalar nada

La imagen de JetPack a veces trae `jammy` y `jammy-security`, pero no `jammy-updates`. Algunos paquetes de la imagen, como `libusb-1.0-0`, son más nuevos que los de `jammy`. Cuando después se instala un paquete `-dev` que exige la misma versión, apt baja la versión de la biblioteca. En la puesta en marcha, eso rompió la detección de la cámara por USB en el ZED SDK y produjo un fallo de segmentación en `ZED_Diagnostic`.

Revisar:

```bash
cat /etc/apt/sources.list
```

Si `jammy-updates` no aparece como línea `deb` activa, agregarlo:

```bash
echo "deb http://ports.ubuntu.com/ubuntu-ports/ jammy-updates main restricted universe multiverse" | sudo tee -a /etc/apt/sources.list
sudo apt update
```

## 4. SSD SATA como `/data` (solo sin NVMe)

### 4a. Conexión

Con la placa apagada, instalar el adaptador y el SSD en la ranura M.2 Key-M. La ranura da 3,3 V; los 5 V del disco se toman del conector GPIO:

- Pin 2 del GPIO (5 V) → pin 7 de alimentación SATA.
- Pines 6 y 14 del GPIO (GND) → pines 4 y 9 de alimentación SATA.

Confirmar la distribución de pines de la placa antes de cablear.

### 4b. Particionar y formatear

```bash
lspci
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT,MODEL
```

Si el controlador SATA y el disco aparecen (normalmente como `/dev/sda`):

```bash
sudo parted /dev/sda --script mklabel gpt mkpart primary ext4 0% 100%
sudo mkfs.ext4 -L data /dev/sda1
```

### 4c. Montaje permanente

```bash
sudo mkdir -p /data
sudo mount /dev/sda1 /data
sudo blkid /dev/sda1
```

Con el UUID que muestra `blkid`:

```bash
echo "UUID=<uuid>  /data  ext4  defaults  0  2" | sudo tee -a /etc/fstab
sudo chown $USER:$USER /data
sudo umount /data && sudo mount -a && df -h /data
```

Apagar y encender la Jetson, y comprobar con `df -h /data` que el disco se monta solo.

### 4d. Usar `/data` para el trabajo

La microSD es lenta y soporta pocas escrituras. Los espacios de trabajo de ROS 2 y los repositorios van en `/data`:

```bash
mkdir -p /data/ros2_ws/src /data/github
ln -s /data/github ~/github
```

## 5. CUDA y paquetes de JetPack

```bash
cat /etc/nv_tegra_release
sudo apt update
sudo apt install nvidia-jetpack nvidia-jetpack-dev -y
sudo apt install cuda-toolkit-12-6 -y
```

`nvidia-jetpack-dev` es necesario para que CMake encuentre `CUDA_TOOLKIT_ROOT_DIR` al compilar `zed-ros2-wrapper`. Si falta, el error aparece en el paso 8.

## 6. ROS 2 Humble y Cyclone DDS

### 6a. ROS 2 Humble

```bash
sudo apt install software-properties-common curl -y
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list
sudo apt update && sudo apt install ros-humble-ros-base ros-dev-tools -y
echo 'source /opt/ros/humble/setup.bash' >> ~/.bashrc
source ~/.bashrc
sudo apt install ros-humble-demo-nodes-cpp ros-humble-demo-nodes-py -y
```

### 6b. rosdep

```bash
sudo rosdep init
rosdep update
```

### 6c. Cyclone DDS con `127.0.0.1` como primer par

Sin la dirección `127.0.0.1` como **primer** par, las llamadas de servicio a los nodos componibles se quedan esperando: `component_container_isolated` arranca, no usa CPU ni GPU y no carga ningún nodo. Esa fue la causa de los primeros fallos al lanzar la ZED.

```bash
sudo apt install ros-humble-rmw-cyclonedds-cpp -y
mkdir -p ~/.ros
cat > ~/.ros/cyclone_dds.xml << EOF
<?xml version="1.0" encoding="UTF-8" ?>
<CycloneDDS>
  <Domain>
    <General>
      <Interfaces>
        <NetworkInterface name="<interfaz>" multicast="false"/>
      </Interfaces>
    </General>
    <Discovery>
      <Peers>
        <Peer address="127.0.0.1"/>
        <Peer address="<ip-de-otro-equipo>"/>
      </Peers>
    </Discovery>
  </Domain>
</CycloneDDS>
EOF
echo 'export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp' >> ~/.bashrc
echo 'export CYCLONEDDS_URI=file://$HOME/.ros/cyclone_dds.xml' >> ~/.bashrc
source ~/.bashrc
```

El descubrimiento es mutuo: los demás equipos también deben tener la IP de la Jetson entre sus pares. Probar entre dos equipos:

```bash
ros2 run demo_nodes_cpp talker     # en la Jetson
ros2 run demo_nodes_cpp listener   # en otro equipo
```

## 7. ZED SDK

### 7a. pip antes del instalador

Sin `pip`, el paso de la API de Python del instalador falla sin avisar.

```bash
sudo apt install python3-pip -y
```

### 7b. Descargar la versión correcta

En la página de versiones de Stereolabs, elegir Jetson y la opción que coincide con la versión de L4T. Para L4T R36.5 se necesita el ZED SDK 5.2.2 o posterior; las versiones 5.2.x anteriores no lo soportan.

### 7c. Instalar y optimizar los modelos

```bash
chmod +x ZED_SDK_Tegra_L4T*.zstd.run
./ZED_SDK_Tegra_L4T*.zstd.run
```

Aceptar los ejemplos, el módulo de IA y detección de objetos, y la API de Python. Con el paso 3 hecho, la dependencia `libusb-1.0-0-dev` se instala sin bajar de versión.

Dejar que el instalador optimice todos los modelos de IA en la misma pasada. En la Orin Nano tarda de 30 a más de 60 minutos por modelo (profundidad NEURAL LIGHT, NEURAL y NEURAL PLUS, más los modelos de detección elegidos). Se puede vigilar en otra terminal con `sudo tegrastats --interval 500`. Que `GR3D_FREQ` esté en 0 % al comienzo de cada modelo es normal.

### 7d. Verificar con la cámara

```bash
lsusb | grep 2b03
/usr/local/zed/tools/ZED_Diagnostic -c
python3 -m json.tool ZED_Diagnostic_Results.json | grep -i usb
```

La interfaz principal de la cámara debe mostrar `"USBMode": 3`. Una entrada aparte con `USBMode: 2` para la interfaz HID/IMU es normal. La línea `"GMSL DRIVER Diagnostic: Failed"` no aplica a la ZED 2i: GMSL es de la línea ZED X.

En RobertUN la cámara se conecta con un cable USB 3 certificado de 10 Gbit/s.

## 8. Compilar y lanzar `zed-ros2-wrapper`

```bash
cd /data/ros2_ws/src && git clone https://github.com/stereolabs/zed-ros2-wrapper.git
sudo apt install ros-humble-zed-msgs ros-humble-point-cloud-transport ros-humble-point-cloud-transport-plugins -y
cd /data/ros2_ws && rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install --cmake-args=-DCMAKE_BUILD_TYPE=Release --packages-skip zed_debug --parallel-workers $(nproc)
echo 'source /data/ros2_ws/install/local_setup.bash' >> ~/.bashrc && source ~/.bashrc
```

Antes de cada lanzamiento, buscar contenedores que hayan quedado de una sesión anterior. Compiten por la cámara y bloquean el nodo:

```bash
ps aux | grep component_container
pkill -f component_container_isolated && pkill -f robot_state_publisher
```

Lanzar:

```bash
export ZED_SDK_VERBOSE=1
ros2 launch zed_wrapper zed_camera.launch.py camera_model:=zed2i
```

Con los modelos ya optimizados y Cyclone DDS bien configurado, la cámara arranca en segundos. Si el proceso se queda más de un minuto sin usar CPU ni GPU, revisar los pasos 6c y 7c.

Comprobar que llegan datos, no solo que existen los tópicos:

```bash
ros2 topic list | grep zed
ros2 topic hz /zed/zed_node/rgb/color/rect/image
```

En la puesta en marcha, con profundidad NEURAL LIGHT, la imagen llegó a unos 10 Hz. La inferencia de profundidad, no la captura de la cámara, fija esa tasa.

## 9. Modo de máximo rendimiento

Las Orin Nano «Super» tienen un tercer modo de potencia por encima de los de 15 W y 25 W, así que `-m 0` no es necesariamente el máximo. Revisar la tabla primero:

```bash
grep 'POWER_MODEL ID' /etc/nvpmodel.conf
sudo nvpmodel -m <id-del-modo-máximo>
sudo jetson_clocks
sudo nvpmodel -q
```

En la Jetson del proyecto, el modo máximo fue `MAXN_SUPER`, con ID 2; confirmarlo en cada placa. El ajuste no se conserva al reiniciar: hay que repetirlo después de cada encendido.

## Resumen de los problemas encontrados

| Problema | Dónde se evita |
| --- | --- |
| Falta el repositorio `jammy-updates`: apt baja la versión de `libusb` y el ZED SDK falla | Paso 3, antes de instalar nada |
| El instalador del ZED SDK falla en la API de Python sin `pip` | Paso 7a |
| Sin `127.0.0.1` como primer par de Cyclone DDS, el nodo de la ZED no carga | Paso 6c |
| No se puede instalar el sistema en un SSD SATA con adaptador M.2 | Paso 0 |
| `nvpmodel -m 0` no es el modo máximo en las Orin Nano «Super» | Paso 9 |
