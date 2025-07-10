

prerequisites.
```
tdnf makecache
tdnf install -y git docker docker-buildx
systemctl enable docker
systemctl start docker
```

Optional: classic make minimal iso build with official remote sources
```
# Insert here the classic make build process
```

Clone photon-os-installer.
```
RELEASE="4.0"
mkdir -p $HOME/repo/$RELEASE
cd $HOME/repo/$RELEASE
git clone https://github.com/vmware/photon-os-installer
```

Create configuration files.
```
cd $HOME/repo/4.0/photon-os-installer/examples/iso

# create iso_40.yaml
sudo cat <<EOFISO40 | sudo tee ./iso_40_minimal.yaml
function: build-iso

photon_release_version: "4.0"

packageslist_file: packages_minimal.json

initrd_pkgs_list_file: packages_installer_initrd.json

# uncomment for non-interactive install
#boot_cmdline_param: ks=minimal_ks.yaml

repo_paths:
  - /poi/RPMS # this works only if the Dockerfile is used
  - https://packages.vmware.com/photon/\$releasever/photon_updates_\$releasever_\$basearch

iso_files:
    "https://raw.githubusercontent.com/vmware/photon/5.0/support/poi/configs/iso/sample_ks.cfg": isolinux/
    "https://raw.githubusercontent.com/vmware/photon/5.0/EULA.txt": ""
    "https://raw.githubusercontent.com/vmware/photon/5.0/NOTICE-Apachev2": ""
    "https://raw.githubusercontent.com/vmware/photon/5.0/NOTICE-GPL2.0": ""
    "https://raw.githubusercontent.com/vmware/photon/5.0/support/poi/configs/iso/open_source_license.tar.gz": ""

initrd_files:
    packages_installer_initrd.json: installer/
    "https://raw.githubusercontent.com/vmware/photon/5.0/support/poi/configs/iso/sample_ui.cfg": installer/
    "https://raw.githubusercontent.com/vmware/photon/5.0/EULA.txt": installer/
EOFISO40
```


Switch to docker directory.
```
cd $HOME/repo/$RELEASE/photon-os-installer/docker
```

Actual Dockerfile for the stig-hardening-aware installer interoperable with Ph4 : [Dockerfile](https://github.com/user-attachments/files/21170905/Dockerfile.txt)

Build the container.
```
# credentials
docker login
CONTAINERNAME="photon-os-installer"
# This still fails. See https://github.com/vmware/photon-os-installer/issues/35 (edited 9th July 2025).
docker buildx build -t $CONTAINERNAME --build-context poi-helper=/root/repo/4.0/photon-os-installer .
```

Make the iso.
```
cd /$HOME/repo/4.0/photon-os-installer/examples/iso
# -v /$HOME/repo/4.0/photon-os-installer/examples/iso:/workdir : Here are all .json and .yaml files
# -v /$HOME/4.0/stage:/repo : Here is the local repository done by classic make build
docker run --rm --privileged -v /dev:/dev -v /$HOME/repo/4.0/photon-os-installer/examples/iso:/workdir $CONTAINERNAME photon-iso-builder -y iso_40_minimal.yaml
```

