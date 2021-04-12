Here a code snippet on how to upgrade Photon OS.

```
# fix repo if necessary. sed must already be present
if [ `cat /etc/yum.repos.d/photon.repo | grep -o "packages.vmware.com/photon" | wc -l` -eq 0 ]; then
	cd /etc/yum.repos.d/
	sed -i 's/dl.bintray.com\/vmware/packages.vmware.com\/photon\/$releasever/g' photon.repo photon-updates.repo photon-extras.repo photon-debuginfo.repo
fi
tdnf distro-sync -y
tdnf update -y
tdnf -y install photon-upgrade

photon-upgrade.sh
```