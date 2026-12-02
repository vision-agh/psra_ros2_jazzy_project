# Roboracer – instalacja (Jetson, ROS 2 Jazzy)

Przygotowane dla Jetson Orin Nano Super, JetPack 7 (L4T R39.2), Ubuntu 24.04.

---

## 1. ROS 2 Jazzy

```bash
sudo apt update && sudo apt install -y locales software-properties-common curl
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
sudo add-apt-repository -y universe

# źródło apt ROS 2
V=$(curl -s https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest | grep -F '"tag_name"' | awk -F'"' '{print $4}')
curl -fL -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${V}/ros2-apt-source_${V}.noble_all.deb"
sudo dpkg -i /tmp/ros2-apt-source.deb

sudo apt update
sudo apt install -y ros-jazzy-ros-base ros-dev-tools   # z RViz: ros-jazzy-desktop
sudo rosdep init && rosdep update
echo 'source /opt/ros/jazzy/setup.bash' >> ~/.bashrc && source ~/.bashrc
```

## 2. Workspace + paczki F1TENTH

Utwórz folder `PSRiA` w katalogu domowym (`/home/epas/`), jeśli jeszcze nie istnieje. Każdy zespół tworzy w nim własny, dedykowany folder roboczy o wybranej nazwie – poniżej oznaczony jako `XXX`.

```bash
mkdir -p ~/PSRiA/XXX/src && cd ~/PSRiA/XXX/src
git clone --recursive -b jazzy-devel https://github.com/f1tenth/f1tenth_system.git
cd ~/PSRiA/XXX
rosdep install --from-paths src -i -y
sudo apt install -y ros-jazzy-asio-cmake-module   # rosdep tego nie dociąga, bez tego pada vesc_driver
colcon build --symlink-install
```

## 3. Lidar RPLIDAR C1 (C1M1-R2)

Wersja z apt (`ros-jazzy-rplidar-ros`) nie obsługuje C1 – użyj brancha `ros2` z GitHuba.

```bash
cd ~/PSRiA/XXX/src
git clone -b ros2 https://github.com/Slamtec/rplidar_ros.git
cd ~/PSRiA/XXX
colcon build --symlink-install --packages-select rplidar_ros
sudo usermod -aG dialout $USER     # dostęp do /dev/ttyUSB0, potem wyloguj się i zaloguj
```

Test (powinno być `/scan` ~10 Hz):

```bash
ros2 launch rplidar_ros rplidar_c1_launch.py serial_port:=/dev/ttyUSB0
ros2 topic hz /scan
```

Lepiej podawać stały link z `/dev/serial/by-id/` (nie zmieni się po podłączeniu VESC).

## 4. Kamera RealSense D435i

Wersja `ros2-master` wymaga nowszego librealsense niż jest w apt (2.59.1) – użyj wersji **4.59.1**.

```bash
cd ~/PSRiA/XXX/src
git clone https://github.com/IntelRealSense/realsense-ros.git
cd realsense-ros && git checkout -B jazzy-4.59.1 4.59.1
cd ~/PSRiA/XXX
rosdep install --from-paths src/realsense-ros -i -y      # instaluje ros-jazzy-librealsense2
colcon build --symlink-install --packages-up-to realsense2_camera realsense2_description
```

Test (kamera w porcie **USB 3**):

```bash
rs-enumerate-devices -s
ros2 launch realsense2_camera rs_launch.py enable_gyro:=true enable_accel:=true unite_imu_method:=2
```

## 5. Uruchomienie (bringup)

> **Uwaga:** jeśli na jednym Jetsonie pracują dwa zespoły, **nie dodawaj** `install/setup.bash` do `~/.bashrc` – uruchamiaj go ręcznie w każdym terminalu.

`bringup_launch.py` uruchamia cały podstawowy zestaw sterowników auta F1TENTH / Roboracer.

Przed bringupem sprawdź porty urządzeń w `src/f1tenth_system/f1tenth_stack/config/`.

```bash
source ~/PSRiA/XXX/install/setup.bash
ros2 launch f1tenth_stack bringup_launch.py
```
