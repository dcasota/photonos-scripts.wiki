
1. Install Photon OS (eg. on Azure photon-azure-3.0-9355405.vhd), login as root user
2. Use the latest photon-os-installer: run the following script to install photon-os-installer and to run ```make image```


```
if [ `cat /etc/yum.repos.d/photon.repo | grep -o "packages.vmware.com/photon" | wc -l` -eq 0 ]; then
	cd /etc/yum.repos.d/
	sed -i 's/dl.bintray.com\/vmware/packages.vmware.com\/photon\/$releasever/g' photon.repo photon-updates.repo photon-extras.repo photon-debuginfo.repo
fi
# run distro-sync as first test if the make image is broken
tdnf makecache
tdnf distro-sync -y
tdnf install -y kpartx git bc build-essential createrepo_c texinfo wget python3-pip tar dosfstools cdrkit rpm-build
pip3 install docker==2.3.0

# use latest photon-os-installer
pip3 install git+https://github.com/vmware/photon-os-installer.git
# specify the photon os branch
git clone -b 4.0 https://github.com/vmware/photon.git
cd photon/
make -j$((`nproc`+1)) image IMG_NAME=iso THREADS=10
```

Sometimes the process breaks and has to be restarted. Here some troubleshooting info.

# "Failed during building package"
This occured eg. on 'Building rpm is failed /usr/src/photon/SPECS/kafka.spec'. The workaround is to restart the process with less parallel threads.
```make -j4 image IMG_NAME=iso THREADS=4```

# "error: metadata-generation-failed"
This version conflict caused issue occured on `pip3 install photon-os-installer.git` and ended with `error: invalid command 'egg_info'`.
Try this:
```
python -m pip install --upgrade pip
pip3 install --upgrade pip
pip3 install setuptools ez_setup
```

# error openjdk17 build during make build of Photon OS iso on WSL2
Package build openjdk17-17.0.8 fails when using Photon OS on WSL2 as make build environment.
The logfile indicates the reason.
```
checking for cygpath... [not found]
checking for wslpath... [not found]
checking for cmd.exe... [not found]
```
Solution or workaround: none
Remarks:
The root cause hasn't been identified yet. /bin/wslpath is present. Accordingly to the logfile, the installation meccano can detect wsl, but identified the environment as wsl1.

# update sources
To update the source e.g. Photon OS 4.0, run the following commands:
```
cd /photon
git fetch
git merge origin/4.0
```