This recipe shows how to configure a Laptop for NVidia-based video-analytics.


## Prerequisites
- Laptop Lenovo Yoga Pro i9 with installed software drivers for NVIDIA RTX4070 GPU on Microsoft Windows 11
  https://docs.nvidia.com/cuda/wsl-user-guide/index.html#nvidia-compute-software-support-on-wsl-2
- [Install Photon OS on WSL2](https://github.com/dcasota/photonos-scripts/wiki/Photon-OS-on-WSL2) on the laptop. On Photon OS check `nvidia-smi`, `/dev/video0`, `v4l-utils`, and NVidia Container Toolkit.


First install initool to modify ini files.
```
sudo tdnf install -y curl tar git build-essential
curl -J -L -O https://sourceforge.net/projects/mlton/files/mlton/20210117/mlton-20210117-1.amd64-linux-glibc2.31.tgz
sudo tar -xzvf mlton-20210117-1.amd64-linux-glibc2.31.tgz
cd mlton-20210117-1.amd64-linux-glibc2.31
sudo make
cd ..
git clone https://github.com/dbohdan/initool
cd initool
sudo make
sudo cp ./initool /sbin/initool
cd ..
sudo rm -r -f mlton-20210117-1.amd64-linux-glibc2.31
sudo rm mlton-20210117-1.amd64-linux-glibc2.31.tgz
sudo rm -r -f initool
```



Pull the deepstream docker container. See https://catalog.ngc.nvidia.com/orgs/nvidia/containers/deepstream.
```
# user = $oauthtoken
# password = <APIKey>
sudo docker login nvcr.io 
sudo docker pull nvcr.io/nvidia/deepstream:6.4-gc-triton-devel
```

To make use of the video camera, we have to pass /dev/video0 to the docker container. The following docker run command maps video, v4l-utils, /sbin to make use of initool and map default port 8554 to 443. 
```
# sudo docker run --gpus all -it --rm -p 8554:8554 nvcr.io/nvidia/deepstream:6.4-gc-triton-devel
sudo docker run --gpus all --privileged -v /dev/video0:/dev/video0 -v $HOME/v4l-utils/build/utils:/v4l-utils -v /sbin:/sbin -it -p 8554:443 nvcr.io/nvidia/deepstream:6.4-gc-triton-devel
```

Insight the container, check if the /dev/video0 source still is present.
```
ln -s /v4l-utils/v4l2-ctl/v4l2-ctl /sbin/v4l2-ctl
v4l2-ctl --all
```

Insight the container, install additional prerequisites.
```
/opt/nvidia/deepstream/deepstream-6.4/user_additional_install.sh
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