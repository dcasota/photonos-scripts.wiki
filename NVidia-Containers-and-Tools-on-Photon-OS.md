

## Isaac ROS

To make run Nvidia Isaac ROS, first prepare on Photon OS on WSL2 as described in https://github.com/dcasota/photonos-scripts/wiki/Photon-OS-on-WSL2.
Then use the code snippets below.

Useful weblinks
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
cd $HOME

# tao toolkit
sudo tdnf install -y wget unzip python3-pip
sudo pip3 install --upgrade pip
sudo pip3 install virtualenvwrapper
export VIRTUALENVWRAPPER_PYTHON=/usr/bin/python3
source /usr/bin/virtualenvwrapper.sh
mkvirtualenv -p /usr/bin/python3 launcher
sudo pip3 install jupyterlab
sudo pip3 install nvidia-tao

export TERM=linux
sudo tdnf install -y git git-lfs
sudo usermod -aGdocker localuser
newgrp docker
sudo git clone https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_common
cd isaac_ros_common/
./scripts/run_dev.sh
```

## Vulkansdk
See Nvidia VulkanSDK https://developer.nvidia.com/vulkan.

```
cd $HOME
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

## X Virtual Frame Buffer

To make run GPU supported in docker container for 3D rendering, the nvidia container runtime https://developer.nvidia.com/blog/gpu-containers-runtime is a prerequisite. In addition, a virtual display must be passed into the container, e.g. `docker run -v /tmp/.X11-unix:/tmp/.X11-unix -e DISPLAY=:1`. For this, X Virtual frame buffer makes applications run on the X server outside of the container and utilize the GPU device on the host machine.

Useful weblinks:
- https://medium.com/@benjamin.botto/opengl-and-cuda-applications-in-docker-af0eece000f1
- https://medium.com/@renaldaszioma/how-to-run-unity-rendering-on-amazon-cloud-or-without-monitor-699eed0ce963
- https://stackoverflow.com/questions/69671382/how-to-run-chrome-in-xvfb-with-gpu-nvidia-supported
- https://boygiandi.medium.com/ch%E1%BA%A1y-chrome-v%E1%BB%9Bi-gpu-tr%C3%AAn-instance-ec2-aws-69369d73235a

Afaik, Photon OS does not include a xvfb package. The following recipe installs packages from Fedora repository.
```
# https://koji.fedoraproject.org/koji/buildinfo?buildID=
sudo tdnf install -y pixman libxkbcommon libxkbcommon-x11 libxt audit libunwind libxfont2 libglvnd-glx rpm-build

sudo rpm -ivh https://kojipkgs.fedoraproject.org//packages/libxkbfile/1.1.2/1.eln133/x86_64/libxkbfile-1.1.2-1.eln133.x86_64.rpm
sudo rpm -ivh https://kojipkgs.fedoraproject.org//packages/xkbcomp/1.4.6/7.eln133/x86_64/xkbcomp-1.4.6-7.eln133.x86_64.rpm
sudo rpm -ivh https://kojipkgs.fedoraproject.org//packages/xkeyboard-config/2.40/2.eln133/noarch/xkeyboard-config-2.40-2.eln133.noarch.rpm

sudo rpm -ivh https://kojipkgs.fedoraproject.org//packages/libXmu/1.1.4/1.fc38/x86_64/libXmu-1.1.4-1.fc38.x86_64.rpm
sudo rpm -ivh https://kojipkgs.fedoraproject.org//packages/xorg-x11-xauth/1.1.1/2.fc36/x86_64/xorg-x11-xauth-1.1.1-2.fc36.x86_64.rpm
sudo rpm -ivh https://kojipkgs.fedoraproject.org//packages/mesa/22.1.7/1.fc36/x86_64/mesa-libglapi-22.1.7-1.fc36.x86_64.rpm
sudo rpm -ivh https://kojipkgs.fedoraproject.org//packages/xorg-x11-server/1.20.14/28.fc38/x86_64/xorg-x11-server-common-1.20.14-28.fc38.x86_64.rpm
sudo rpm -ivh https://kojipkgs.fedoraproject.org//packages/xorg-x11-server/1.20.14/26.fc38/x86_64/xorg-x11-server-Xvfb-1.20.14-26.fc38.x86_64.rpm

/bin/Xvfb --help
```

