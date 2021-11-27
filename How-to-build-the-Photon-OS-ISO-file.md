
1. Install Photon OS 3.0
2. Use the latest photon-os-installer: run the following script to install photon-os-installer and to run ```make image```


```
if [ `cat /etc/yum.repos.d/photon.repo | grep -o "packages.vmware.com/photon" | wc -l` -eq 0 ]; then
	cd /etc/yum.repos.d/
	sudo sed -i 's/dl.bintray.com\/vmware/packages.vmware.com\/photon\/$releasever/g' photon.repo photon-updates.repo photon-extras.repo photon-debuginfo.repo
fi
sudo tdnf distro-sync -y
sudo tdnf install -y kpartx git bc build-essential createrepo_c texinfo wget python3-pip
sudo pip3 install docker==2.3.0
sudo pip3 install git+https://github.com/vmware/photon-os-installer.git
sudo git clone https://github.com/vmware/photon.git
cd photon
sudo make image IMG_NAME=iso
```