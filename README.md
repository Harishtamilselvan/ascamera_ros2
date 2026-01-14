Perfect — now that we **know your HP60C works, streams, and publishes depth/points**, here is a **clean, reproducible, production-grade setup script** that you can **reuse on any machine**.

I’ll give you **ONE canonical flow**, exactly how we do it in AMR R&D.

---

# ✅ COMPLETE HP60C SETUP & RUN SCRIPT (ROS 2 Humble)

This assumes:

* Ubuntu 22.04
* ROS 2 Humble installed
* HP60C connected via USB

---

## 📁 1. Workspace Setup (ONE TIME)

```bash
mkdir -p ~/ascam_ros2_ws/src
cd ~/ascam_ros2_ws/src
```

Clone / copy the **ascamera** package here (as you already did):

```bash
ls ascamera
```

You must see:

```
CMakeLists.txt
configurationfiles/
launch/
src/
include/
```

---

## 🔧 2. System Dependencies (ONE TIME)

```bash
sudo apt update
sudo apt install -y \
  libusb-1.0-0-dev \
  libudev-dev \
  v4l-utils \
  ros-humble-image-transport \
  ros-humble-image-transport-plugins \
  ros-humble-cv-bridge \
  ros-humble-camera-info-manager \
  ros-humble-tf2 \
  ros-humble-tf2-ros \
  ros-humble-rviz2
```

---

## 🔐 3. USB Permission Fix (CRITICAL – ONE TIME)

Create udev rule:

```bash
sudo nano /etc/udev/rules.d/99-hp60c.rules
```

Paste **exactly** this:

```text
SUBSYSTEM=="usb", ATTR{idVendor}=="3482", ATTR{idProduct}=="6723", MODE="0666", GROUP="video"
```

Apply rules:

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
```

Add yourself to video group:

```bash
sudo usermod -aG video $USER
```

👉 **REBOOT REQUIRED**

---

## 🏗️ 4. Build the Workspace

```bash
cd ~/ascam_ros2_ws
colcon build --symlink-install
```

Source it:

```bash
source install/setup.bash
```

(Optional but recommended)

```bash
echo "source ~/ascam_ros2_ws/install/setup.bash" >> ~/.bashrc
```

---

## 📷 5. Run HP60C Camera Node

```bash
ros2 launch ascamera hp60c.launch.py
```

### ✅ Expected SUCCESS LOG (key lines)

You **must** see:

```
camera opened
start streaming
set depth resolution
set rgb resolution
```

---

## 📡 6. Verify Topics

```bash
ros2 topic list
```

You should see:

```
/ascamera_hp60c/camera_publisher/depth0/image_raw
/ascamera_hp60c/camera_publisher/depth0/points
/ascamera_hp60c/camera_publisher/rgb0/image
```

---

## 🧭 7. Publish Required TF (MANDATORY FOR RViz / SLAM)

**Open NEW terminal:**

```bash
source ~/ascam_ros2_ws/install/setup.bash
```

Run static TF:

```bash
ros2 run tf2_ros static_transform_publisher \
0 0 0 0 0 0 \
map \
ascamera_hp60c_link
```

Leave this running.

---

## 👀 8. View Depth Cloud in RViz2

**Open another terminal:**

```bash
rviz2
```

### RViz Configuration

#### Global Options

```text
Fixed Frame = map
```

#### Add → PointCloud2

```text
Topic:
/ascamera_hp60c/camera_publisher/depth0/points

Reliability Policy: Best Effort
Size: 0.01
Color Transformer: AxisColor
Axis: Z
```

👉 Scroll mouse to zoom out
👉 You should now **see 3D depth cloud**

---

## 🖼️ 9. (Optional) View Images

```bash
rqt_image_view
```

Select:

```
/ascamera_hp60c/camera_publisher/rgb0/image
```

 
