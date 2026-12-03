# IMX477 camera setup on Jetson

[![Driver ships with OS](https://img.shields.io/badge/driver-ships_with_OS-blue)](https://developer.nvidia.com/embedded/jetson-linux)
[![JetPack 7.2](https://img.shields.io/badge/JetPack_7.2-L4T_39.2.0-blue?logo=nvidia&logoColor=white)](https://developer.nvidia.com/embedded/jetpack)
[![JetPack 7.2.1](https://img.shields.io/badge/JetPack_7.2.1-L4T_39.2.1-blue?logo=nvidia&logoColor=white)](https://developer.nvidia.com/embedded/jetpack)
[![JetPack 7.2.2](https://img.shields.io/badge/JetPack_7.2.2-L4T_39.2.2-blue?logo=nvidia&logoColor=white)](https://developer.nvidia.com/embedded/jetpack)

NVIDIA Jetson Orin setup for Sony IMX477, a 12.3 MP 1/2.3" stacked back-side illuminated CMOS sensor with 1.55 µm pixels. JetPack supports it out of the box with `nv_imx477` driver.

- 10-bit RAW output
- 3840×2160 @ 30 fps
- 1920×1080 @ 60 fps
- 2-lane MIPI CSI-2 on cam0 or cam1
- Argus ISP tuning

![Kurokesu camera modules connected to Jetson Orin NX developer kit over CSI ribbon cables.](./docs/kurokesu-on-jetson.jpg)

*IMX477 camera modules are available at [kurokesu.com](https://www.kurokesu.com/item/477C-CSI)*

## Setup

Connect camera to CSI port with Jetson powered off.

Use Jetson-IO to configure CSI connector:

```bash
sudo /opt/nvidia/jetson-io/jetson-io.py
```

Navigate menu:

1. Configure Jetson 22pin CSI Connector
2. Configure for compatible hardware
3. Select port configuration:

    - `Camera IMX477-A` - cam0
    - `Camera IMX477-C` - cam1
    - `Camera IMX477 Dual` - cam0 + cam1

4. Save pin changes
5. Save and reboot to reconfigure pins

After reboot, verify sensor is detected:

```bash
sudo dmesg | grep imx477
```

Expected output:

```text
imx477 9-001a: tegracam sensor driver:imx477_v2.0.6
tegra-camrtc-capture-vi tegra-capture-vi: subdev imx477 9-001a bound
```

On JetPack 7.2.2, install [tuning](#camera-tuning) first. Start live preview:

```bash
gst-launch-1.0 -e nvarguscamerasrc sensor-id=0 ! \
   'video/x-raw(memory:NVMM),width=1920,height=1080,framerate=30/1' ! \
   queue ! nv3dsink
```

On headless systems, capture a still image instead:

```bash
gst-launch-1.0 -q nvarguscamerasrc sensor-id=0 num-buffers=60 ! \
   'video/x-raw(memory:NVMM),width=1920,height=1080,framerate=30/1' ! \
   nvjpegenc ! multifilesink location=test.jpg max-files=1
```

## Driver

IMX477 runs on NVIDIA `nv_imx477` driver, based on RidgeRun driver for Raspberry Pi HQ Camera. Camera tools and kernel log list sensor as `imx477`.

## Camera tuning

JetPack 7.2.0 and 7.2.1 load stock IMX477 NITO tuning on their own. JetPack 7.2.2 reads Argus tuning from `.isp` files and does not ship one for IMX477. Without it, image comes out warm and dark.

On 7.2.0 and 7.2.1, copying tuning file is optional and keeps tuning ready for upgrade to 7.2.2.

Clone this repository:

```bash
cd ~
git clone https://github.com/Kurokesu/imx477-jetson-driver.git
```

Copy tuning file for each port in use and restart Argus:

```bash
cd ~/imx477-jetson-driver
sudo cp tuning/imx477.isp /var/nvidia/nvcam/settings/jakku_front_RBPCV3.isp  # cam0
sudo cp tuning/imx477.isp /var/nvidia/nvcam/settings/jakku_rear_RBPCV3.isp   # cam1
sudo systemctl restart nvargus-daemon
```

*Argus picks tuning by port, so dual camera needs both copies.*

To restore default tuning, remove tuning files and restart Argus:

```bash
sudo rm /var/nvidia/nvcam/settings/jakku_*_RBPCV3.isp
sudo systemctl restart nvargus-daemon
```

## Output formats

Sensor modes, selected with Argus `sensor-mode` or V4L2 `sensor_mode`:

| Mode | Resolution | Lanes | Bit depth | V4L2 format | Data rate / lane | Max fps |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 3840×2160 | 2 | 10 | `RG10` | 1500 Mbps | 30 fps |
| 1 | 1920×1080 | 2 | 10 | `RG10` | 1500 Mbps | 60 fps |

*Without `sensor-mode`, `nvarguscamerasrc` picks mode from requested resolution and frame rate.*

### Raw V4L2

Install `v4l-utils`:

```bash
sudo apt install -y v4l-utils
```

Stream 1920×1080 raw frames and report frame rate:

```bash
v4l2-ctl -d /dev/video0 --set-ctrl sensor_mode=1 \
   --set-fmt-video=width=1920,height=1080,pixelformat=RG10
v4l2-ctl -d /dev/video0 --set-ctrl bypass_mode=0,sensor_mode=1 \
   --stream-mmap --stream-count=240 --stream-to=/dev/null
```

Expected output:

```text
<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<< 60.00 fps
<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<< 60.00 fps
<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<< 60.00 fps
```

For 3840×2160, use `sensor_mode=0` with `width=3840,height=2160`.

## FAQ

### Why is image warm and dark?

On JetPack 7.2.2, Argus runs without IMX477 tuning until tuning file is installed. Install [tuning](#camera-tuning) for each port in use. Argus log confirms tuning file is loaded:

```bash
sudo journalctl -u nvargus-daemon -o cat | grep "override file"
```

Expected output (cam0):

```text
---- imager: Found override file [/var/nvidia/nvcam/settings/jakku_front_RBPCV3.isp]. ----
```

## Credits

- [RidgeRun](https://github.com/RidgeRun) for [imx477 driver](https://github.com/RidgeRun/NVIDIA-Jetson-IMX477-RPIV3)
- NVIDIA for maintaining driver in JetPack
