This recipe shows how to configure a Laptop for NVidia-based video-analytics.


## Prerequisites
- Laptop Lenovo Yoga Pro i9 with installed software drivers for NVIDIA RTX4070 GPU on Microsoft Windows 11
  https://docs.nvidia.com/cuda/wsl-user-guide/index.html#nvidia-compute-software-support-on-wsl-2

- [Install Photon OS on WSL2](https://github.com/dcasota/photonos-scripts/wiki/Photon-OS-on-WSL2) on the laptop. On Photon OS check `nvidia-smi`, `/dev/video0`, `v4l-utils`, and NVidia Container Toolkit.

- install initool

  ```
  sudo tdnf install -y curl tar git build-essential gmp-devel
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

## DeepStream Docker Container

Pull the deepstream docker container. See https://catalog.ngc.nvidia.com/orgs/nvidia/containers/deepstream.
```
# user=$oauthtoken
# password=<APIKey>
sudo docker login nvcr.io 
sudo docker pull nvcr.io/nvidia/deepstream:6.4-gc-triton-devel
```

To make use of the video camera, we have to pass /dev/video0 to the docker container. The following docker run command maps video, v4l2-ctl, initool and it maps the default port 8554 to 443. Inside the container, an additional setup is launched and the docker container is exited.
```
# sudo docker run --gpus all -it --rm -p 8554:8554 nvcr.io/nvidia/deepstream:6.4-gc-triton-devel
export DISPLAY=:0
sudo docker run --gpus all --privileged --device /dev/video0 -v $HOME/v4l-utils/build/utils/v4l2-ctl/v4l2-ctl:/sbin/v4l2-ctl -v /sbin/initool:/sbin/initool -it -p 8554:8554/tcp -p 5400:5400/udp nvcr.io/nvidia/deepstream:6.4-gc-triton-devel /bin/bash /opt/nvidia/deepstream/deepstream/user_additional_install.sh
```

Commit changes and start docker container again.
```
ID=`sudo docker ps -a | grep "nvcr.io/nvidia/deepstream:6.4-gc-triton-devel" -m 1 | awk '{ print $1 }'`
Name="deepstreammodified" # lowercase
sudo docker commit $ID $Name
sudo docker run --gpus all --privileged --device /dev/video0 -v $HOME/v4l-utils/build/utils/v4l2-ctl/v4l2-ctl:/sbin/v4l2-ctl -v /sbin/initool:/sbin/initool -e DISPLAY=$DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix -it -p 8554:8554/tcp -p 5400:5400/udp $Name /bin/bash
```

Insight the container, check the usb camera functionality. Here a sample output of `v4l2-ctl --list-devices`.
```
Integrated Camera: Integrated C (usb-vhci_hcd.0-1):
        /dev/video0
        /dev/video1
        /dev/video2
        /dev/video3
        /dev/media0
        /dev/media1
```

`/dev/video0` is our a usb camera source. List a few information about the camera.
```
# List all info about a given device
v4l2-ctl --all -d /dev/video0
# List the cameras pixel formats, images sizes, frame rates
v4l2-ctl --list-formats-ext -d /dev/video0
```

The usb camera light should show on when using gst-launch.
```
gst-launch-1.0 v4l2src device=/dev/video0
```

Check the deepstream-app functionality. Here a sample output of `deepstream-app --version-all`.
```
deepstream-app version 6.4.0
DeepStreamSDK 6.4.0
CUDA Driver Version: 12.4
CUDA Runtime Version: 12.2
TensorRT Version: 8.6
cuDNN Version: 8.9
libNVWarp360 Version: 2.0.1d3
```

## Remote Display
Now, as there is no direct attached display, there must be another method. In this [weblink](https://forums.developer.nvidia.com/t/export-video-stream-from-orin-nano-to-a-remote-display/252813/3) there are two possibilities suggested: RTSP or UDP.
There is a third option using VNC with a dummy display adapter, but it may not function as described [here](https://forums.developer.nvidia.com/t/what-is-the-best-way-to-control-the-jetson-orin-gui-remotely/239615/8) because Photon OS does not include any xserver-xorg-video packages. And the path 'WSL2 > Photon OS > DockerContainer' must be engineered.

### RTSP
Inside the Deepstream Container, install the rtsp-server.
```
curl -J -L -O https://gstreamer.freedesktop.org/src/gst-rtsp-server/gst-rtsp-server-1.20.3.tar.xz
tar -xf gst-rtsp-server-1.20.3.tar.xz
cd gst-rtsp-server-1.20.3
mkdir build
# apt-get install libgstreamer1.0-0 gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly gstreamer1.0-libav gstreamer1.0-tools gstreamer1.0-x gstreamer1.0-alsa gstreamer1.0-gl gstreamer1.0-gtk3 gstreamer1.0-qt5 gstreamer1.0-pulseaudio
# add-apt-repository universe
# apt-get install libgstreamer1.0-dev libgstreamer-plugins-bad1.0-dev libgstreamer-plugins-base1.0-dev libgstreamer-plugins-good1.0-dev
apt install -y libgirepository1.0-dev libgstreamer-plugins-bad1.0-dev
meson setup build/
ninja -C build/
ninja -C build/ install
cd build/examples/
./test-readme
```

On a powershell command, enter `usbipd state`. Search for the usb camera client ip address.

![image](https://github.com/dcasota/photonos-scripts/assets/14890243/1a660d3f-a55f-47c2-bed5-170c39a414bb)


Open VLC player, and enter `rtsp://<usb camera client ip address>:8554/test`. After a few seconds you see the test screen.

<img src="https://github.com/dcasota/photonos-scripts/assets/14890243/fbd706ab-c9c1-4c54-b7db-713988d09fa6" alt="image" width="400">  

Now you can check the test-launch application which uses the usb camera.
Accordingly to `v4l2-ctl --list-formats-ext -d /dev/video0` the usb camera supports the 6 formats. The first is 'MJPG'.

<img src="https://github.com/dcasota/photonos-scripts/assets/14890243/a7f660af-731b-4bf9-aab6-0848b1d9e865" alt="image" width="400">  

Be aware, not every resolution might be good for rtsp. For instance, the highest resolutions 1280x720 never worked, but good results were possible using 640x480. Here's a vl2src-pipeline for 'MJPG'.

```
./test-launch --gst-debug=3 '( v4l2src device=/dev/video0 ! image/jpeg,format=MJPG,width=640,height=480,framerate=30/1 ! jpegparse ! rtpjpegpay name=pay0 pt=96 )'
```

<img src="https://github.com/dcasota/photonos-scripts/assets/14890243/603228a1-5f60-4771-a8e2-655778383cf0" alt="image" width="400">  


## TODO Example 1: Inference using infer_resnet_int8.txt. DOES NOT WORK YET.
Modify Deepstream app configuration to make use of the usb camera. It does not work yet because of the camera parameters, see
https://forums.developer.nvidia.com/t/incorrect-camera-parameters-on-deepstream-6-0/231814.
The sample configuration source1_usb_dec_infer_resnet_int8.txt demonstrates an usb camera source0.
With the initool we can modify the settings of the configuration file.
```
cd /opt/nvidia/deepstream/deepstream/
export inifile="/opt/nvidia/deepstream/deepstream/samples/configs/deepstream-app/source1_usb_dec_infer_resnet_int8.txt"
export bkupinifile="/opt/nvidia/deepstream/deepstream/samples/configs/deepstream-app/source1_usb_dec_infer_resnet_int8.txt.bkup"
export newinifile="/opt/nvidia/deepstream/deepstream/samples/configs/deepstream-app/source1_usb_dec_infer_resnet_int8.txt.new"
cp $inifile $bkupinifile
set -o pipefail
initool set $inifile tiled-display enable 0 \
| initool set - source0 enable 1 \
| initool set - source0 type 1 \
| initool set - source0 camera-width 640 \
| initool set - source0 camera-height 480 \
| initool set - source0 camera-fps-n 30 \
| initool set - source0 camera-fps-d 1 \
| initool set - source0 camera-v4l2-dev-node 0 \
| initool set - sink0 enable 0 \
| initool set - sink1 enable 0 \
| initool set - sink2 enable 1 \
| initool set - sink2 type 4 \
| initool set - sink2 codec 1 \
| initool set - sink2 enc-type 1 \
| initool set - sink2 rtsp-port 8554 \
| initool set - sink2 udp-port 5400 \
| initool set - osd enable 1 \
| initool set - streammux live-source 0 \
| initool set - streammux batch-size 1 \
| initool set - streammux width 640 \
| initool set - streammux height 480 \
| initool set - primary-gie enable 1 \
| initool set - primary-gie batch-size 1 > $newinifile
cp $newinifile $inifile
./bin/deepstream-app -c $newinifile
```

## DOES NOT WORK YET: ERROR extensions/nvdsbase/nvds_scheduler.cpp@184: Failed to set GStreamer pipeline to PLAYING
The following command performs the registration of extensions for the samples in https://docs.nvidia.com/metropolis/deepstream/dev-guide/text/DS_Quickstart.html and starts execute_graph.
```
registry repo sync -n ngc-public
/opt/nvidia/graph-composer/execute_graph.sh deepstream-camera.yaml v4l2-usb-camera.parameters.yaml -d ../common/target_x86_64.yaml
```

## TODO Example 2: usb camera people count. DOES NOT WORK YET.
Make run an example from https://github.com/katjasrz/deepstream-test1-usb-people-count, but it does not work yet because of missing remote display configuration.
```
git clone https://github.com/katjasrz/deepstream-test1-usb-people-count
cd deepstream-test1-usb-people-count
wget https://api.ngc.nvidia.com/v2/models/nvidia/tao/peoplenet/versions/deployable_quantized_v2.5/files/resnet34_peoplenet_int8.etlt
wget https://api.ngc.nvidia.com/v2/models/nvidia/tao/peoplenet/versions/deployable_quantized_v2.5/files/labels.txt
wget https://api.ngc.nvidia.com/v2/models/nvidia/tao/peoplenet/versions/deployable_quantized_v2.5/files/resnet34_peoplenet_int8.txt
mv ./resnet34_peoplenet_int8.etlt ./model/resnet34_peoplenet_int8.etlt
mv ./resnet34_peoplenet_int8.txt ./model/resnet34_peoplenet_int8.txt
mv ./labels.txt ./model/labels.txt
make
./deepstream-test1-usb-people-count camera
```

## TODO Example 3: usb camera picture capture. DOES NOT WORK YET.
Accordingly to this [weblink](https://forums.developer.nvidia.com/t/some-problems-of-command-nvgstcapture-1-0/78513) the open source utility `nvgstcapture-1.0` is used to capture a camera picture. There are two several sources on the web, [here](https://github.com/KevinZhao/nvgstcapture) and [here](https://developer.download.nvidia.com/embedded/L4T/r32-2_Release_v1.0/Nano-TX1/public_sources.tbz2). The 2nd weblink from Nvidia is for their Jetson Nano device.


A similar issue is mentioned in:
- https://forums.developer.nvidia.com/t/error-main-655-failed-to-set-pipeline-to-paused/199533
- https://forums.developer.nvidia.com/t/error-in-running-deepstream-test1/199609


## Used research weblinks
- https://developer.nvidia.com/deepstream-sdk
- https://docs.nvidia.com/metropolis/deepstream/dev-guide/text/DS_sample_configs_streams.html#contents-of-the-package
- https://developer.nvidia.com/video-encode-and-decode-gpu-support-matrix-new
- https://infohub.delltechnologies.com/p/nvidia-metropolis-and-deepstream-sdk-the-fast-lane-to-vision-ai-solutions/
- https://jetsonhacks.com/2022/02/02/in-practice-usb-cameras-on-jetson/
- https://www.nvidia.com/en-us/autonomous-machines/intelligent-video-analytics-platform/
- https://forum.radxa.com/t/rock-3a-camera-streaming-with-rtsp/19272
- https://developer.nvidia.com/embedded/learn/tutorials/first-picture-csi-usb-camera
- https://forums.developer.nvidia.com/t/jetson-nano-faq/82953
- https://jetsonhacks.com/2022/02/02/in-practice-usb-cameras-on-jetson/

