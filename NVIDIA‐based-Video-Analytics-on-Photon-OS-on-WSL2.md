This recipe shows how to configure a Laptop for NVidia-based video-analytics.


## Prerequisites
- Laptop Lenovo Yoga Pro i9 with installed software drivers for NVIDIA RTX4070 GPU on Microsoft Windows 11
  https://docs.nvidia.com/cuda/wsl-user-guide/index.html#nvidia-compute-software-support-on-wsl-2
- [Install Photon OS on WSL2](https://github.com/dcasota/photonos-scripts/wiki/Photon-OS-on-WSL2) on the laptop
- Check `nvidia-smi` on WSL2, must be fully functional.
- The following kernel template will be used [config-ubuntu22.04.txt](https://github.com/dcasota/photonos-scripts/files/13942720/config-ubuntu22.04.txt)

## Modify kernel to enable usb video on WSL2
By default, usb video is not enabled. Hence, the first step is to recompile the kernel by using the kernel template from above.

```
tag="5.15.137.3"
tagname=linux-msft-wsl-${tag}
winusername="dcaso" # c:\users\yourwindowsusername

sudo tdnf install -y git ncurses-devel openssl-devel bc build-essential unzip
cd /usr/local/src
sudo git clone --depth 1 -b ${tagname} https://github.com/microsoft/WSL2-Linux-Kernel.git ${tag}-microsoft-standard
cd ${tag}-microsoft-standard
sudo cp /proc/config.gz config.gz
sudo gunzip config.gz

export TERM=linux
# sudo mv config .config
# make changes
# sudo make menuconfig
curl -J -L -O https://github.com/dcasota/photonos-scripts/files/13942720/config-ubuntu22.04.txt
mv config-ubuntu22.04.txt .config
sudo chmod 777 .config

sudo make clean
sudo make -j$(nproc) KCONFIG_CONFIG=.config
sudo make modules_install -j$(nproc)
sudo make install -j$(nproc)

sudo cp /usr/local/src/${tag}-microsoft-standard/vmlinux /mnt/c/Users/$winusername/
exit
```

## Enable new kernel in .wslconfig
```
# in [wsl2]
echo "kernel=C:\\Users\\$env:username\\vmlinux" >>"$env:userprofile\.wslconfig"
```


## Setup usbip

```
# Open Powershell Terminal (Administrator) and check 
wsl -u localuser -e /bin/bash

localuser [ /mnt/c/Users/dcaso ]$ cat /etc/os-release
NAME="VMware Photon OS"
VERSION="5.0"
ID=photon
VERSION_ID=5.0
PRETTY_NAME="VMware Photon OS/Linux"
ANSI_COLOR="1;34"
HOME_URL="https://vmware.github.io/photon/"
BUG_REPORT_URL="https://github.com/vmware/photon/issues"

# exit
exit

# update wsl
wsl --update

# installation of usbipd
winget install usbipd --force
# this seems to be necessary for the usbip client tool
winget install --interactive --exact dorssel.usbipd-win

# close Powershell Terminal (Administrator)

# In Docker Desktop > Settings > Resources > WSL integration > Enable integration with additional distros: Ph5 > Apply & restart

# reopen Powershell Terminal (Administrator)

# find busid
PS C:\Users\youruser> usbipd list
Connected:
BUSID  VID:PID    DEVICE                                                        STATE
2-4    04f2:b7c1  Integrated Camera, Integrated IR Camera, APP Mode             Not shared
2-10   8087:0033  Intel(R) Wireless Bluetooth(R)                                Not shared
3-2    0bda:8153  Realtek USB GbE Family Controller                             Not shared
4-1    046d:c046  USB-Eingabegerät                                              Not shared
4-3    046d:c316  USB-Eingabegerät                                              Not shared

Persisted:
GUID                                  DEVICE

# bind the preferred device by busid
usbipd bind -b 2-4

# start wsl and exit to background
wsl -u localuser -e /bin/bash
# enter exit

# attach
usbipd attach --wsl -b 2-4

# enter wsl again
wsl -u localuser -e /bin/bash

# install utils
sudo tdnf install -y usbutils

localuser [ /mnt/c/Users/youruser ]# lsusb
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 002: ID 04f2:b7c1 Chicony Electronics Co., Ltd Integrated Camera
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub

# video0 must be present
ls /dev/video0
```

## Install v4l-utils
```
sudo tdnf install -y git meson build-essential which clang doxygen cmake libgssglue json-c systemd-devel libjpeg-turbo libjpeg-turbo-devel libgudev alsa-lib alsa-lib-devel alsa-utils json-c-devel libgssglue-devel libXcursor-devel libXi-devel libXinerama-devel libXrandr-devel ninja-build

sudo tdnf install -y gstreamer gstreamer-devel gstreamer-plugins-base gstreamer-plugins-base-devel libtiff libtiff-devel lttng-tools lttng-ust lttng-ust-devel libglvnd-devel libglvnd-opengl mesa

git clone https://github.com/gjasny/v4l-utils.git
cd v4l-utils

sudo meson setup build/ # sudo meson build/ --reconfigure
sudo ninja -C build install
sudo ninja -C build/
sudo ninja -C build/ install
cd ./build/utils/v4l2-ctl
sudo ./v4l2-ctl --all
```

Here a [sample ](https://github.com/dcasota/photonos-scripts/files/13943056/v4l2-ctl.output.txt) output.

## Install Nvidia Container Toolkit

Configure the Nvidia repository.
```
sudo tdnf install -y curl gpg
sudo curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /etc/pki/rpm-gpg/nvidia-container-toolkit-keyring.gpg
sudo curl -s -L https://nvidia.github.io/libnvidia-container/stable/rpm/nvidia-container-toolkit.repo |sudo tee /etc/yum.repos.d/nvidia-container-toolkit.repo
sudo tdnf makecache
sudo tdnf install -y nvidia-container-toolkit nvidia-docker2
sudo systemctl stop docker
sudo systemctl start docker
```

Pull and configure the deepstream docker container. See https://catalog.ngc.nvidia.com/orgs/nvidia/containers/deepstream.
```
sudo docker login nvcr.io
sudo docker pull nvcr.io/nvidia/deepstream:6.4-gc-triton-devel
sudo docker run --gpus all -it --rm -p 8554:8554 nvcr.io/nvidia/deepstream:6.4-gc-triton-devel
```

Insight the container, install additional prerequisites.
```
/opt/nvidia/deepstream/deepstream# ./user_additional_install.sh
```

## TODO Modify Deepstream app configuration
```
cd samples
# todo
deepstream-app -c configs/deepstream-app/source30_1080p_dec_infer-resnet_tiled_display_int8.txt
```



## Used research weblinks
- https://www.nvidia.com/en-us/autonomous-machines/intelligent-video-analytics-platform/
- https://developer.nvidia.com/deepstream-sdk
- https://github.com/PINTO0309/wsl2_linux_kernel_usbcam_enable_conf/tree/main
- https://infohub.delltechnologies.com/p/nvidia-metropolis-and-deepstream-sdk-the-fast-lane-to-vision-ai-solutions/
- https://developer.nvidia.com/video-encode-and-decode-gpu-support-matrix-new