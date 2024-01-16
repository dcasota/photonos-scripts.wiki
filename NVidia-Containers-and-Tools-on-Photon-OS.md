

## NVIDIA Isaac ROS

To make run Nvidia Isaac ROS on Photon OS on WSL2, first install https://github.com/dcasota/photonos-scripts/wiki/Photon-OS-on-WSL2.

Weblinks
- https://nvidia-isaac-ros.github.io/getting_started/index.html
- https://github.com/NVIDIA-ISAAC-ROS
- https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_common/index.html

```
# install nvidia container toolkit
sudo tdnf install -y curl gpg
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /etc/pki/rpm-gpg/nvidia-container-toolkit-keyring.gpg
curl -s -L https://nvidia.github.io/libnvidia-container/stable/rpm/nvidia-container-toolkit.repo | sudo tee -a /etc/yum.repos.d/nvidia-container-toolkit.repo
sudo tdnf makecache
sudo tdnf install -y nvidia-container-toolkit nvidia-docker2
sudo systemctl stop docker
sudo systemctl start docker

# https://github.com/docker/buildx#manual-download
mkdir -p $HOME/.docker/cli-plugins
cd $HOME/.docker/cli-plugins
wget https://github.com/docker/buildx/releases/download/v0.12.0/buildx-v0.12.0.linux-amd64
mv buildx-v0.12.0.linux-amd64 docker-buildx
sudo chmod +x docker-buildx

# tao toolkit
sudo tdnf install -y wget unzip python3-pip
sudo pip3 install virtualenvwrapper
export VIRTUALENVWRAPPER_PYTHON=/usr/bin/python3
source /usr/bin/virtualenvwrapper.sh
mkvirtualenv -p /usr/bin/python3 launcher
sudo pip3 install jupyterlab
sudo pip3 install nvidia-tao
sudo pip3 install --upgrade pip

export TERM=linux
sudo tdnf install -y git git-lfs
sudo usermod -aGdocker localuser
newgrp docker
sudo git clone https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_common
cd isaac_ros_common/
./scripts/run_dev.sh
```

## vulkansdk
```
sudo tdnf install -y doxygen wayland-devel libxkbcommon-devel wayland-protocols-devel
sudo tdnf install -y libXcursor-devel libXi-devel libXinerama-devel libXrandr-devel ninja-build
git clone https://github.com/glfw/glfw
cd glfw
sudo cmake -S . -B ./build -D GLFW_USE_WAYLAND=1
cd ..

sudo tdnf install -y rpm-build
sudo rpm -ivh https://kojipkgs.fedoraproject.org//packages/xcb-util-keysyms/0.4.0/16.fc35/x86_64/xcb-util-keysyms-0.4.0-16.fc35.x86_64.rpm
sudo rpm -ivh https://kojipkgs.fedoraproject.org//packages/xcb-util-keysyms/0.4.0/16.fc35/x86_64/xcb-util-keysyms-devel-0.4.0-16.fc35.x86_64.rpm

curl -J -L -O https://sdk.lunarg.com/sdk/download/1.3.268.0/linux/vulkansdk-linux-x86_64-1.3.268.0.tar.xz
sudo tar -xvf vulkansdk-linux-x86_64-1.3.268.0.tar.xz
cd 1.3.268.0/
sudo ./vulkansdk
cd ..
```

