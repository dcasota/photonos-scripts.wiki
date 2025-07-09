

prerequisites.
```
tdnf makecache
tdnf install -y git docker docker-buildx
systemctl enable docker
systemctl start docker
```

```
# classic make minimal iso build with official remote sources
# Insert here the classic make build process
```

```
# poi-in-a-container-based minimal iso build with official remote sources of Photon OS 4.0
# credentials
docker login
RELEASE="4.0"
mkdir -p $HOME/repo/$RELEASE
cd $HOME/repo/$RELEASE
git clone https://github.com/vmware/photon-os-installer
```

```
cd $HOME/repo/4.0/photon-os-installer/examples/iso

cp packages_installer_initrd.json packages_installer_initrd.org
sed -i "s/\/poi\/RPMS\/x86_64\/photon-os-installer-2.4-1.ph5.x86_64.rpm/photon-os-installer/" packages_installer_initrd.json
sed -i "s/\/poi\/RPMS\/aarch64\/photon-os-installer-2.4-1.ph5.aarch64.rpm/photon-os-installer/" packages_installer_initrd.json

# create iso_40.yaml
sudo cat <<EOFISO40 | sudo tee ./iso_40_minimal.yaml
function: build-iso

photon_release_version: "4.0"

packageslist_file: packages_minimal.json

initrd_pkgs_list_file: packages_installer_40_initrd.json

# uncomment for non-interactive install
#boot_cmdline_param: ks=minimal_ks.yaml

repo_paths:
  # - /repo/RPMS # this works only if the classic make build has finished
  - https://packages.vmware.com/photon/\$releasever/photon_updates_\$releasever_\$basearch

iso_files:
    "https://raw.githubusercontent.com/vmware/photon/5.0/support/poi/configs/iso/sample_ks.cfg": isolinux/
    "https://raw.githubusercontent.com/vmware/photon/5.0/EULA.txt": ""
    "https://raw.githubusercontent.com/vmware/photon/5.0/NOTICE-Apachev2": ""
    "https://raw.githubusercontent.com/vmware/photon/5.0/NOTICE-GPL2.0": ""
    "https://raw.githubusercontent.com/vmware/photon/5.0/support/poi/configs/iso/open_source_license.tar.gz": ""

initrd_files:
    packages_installer_40_initrd.json: installer/
    "https://raw.githubusercontent.com/vmware/photon/5.0/support/poi/configs/iso/sample_ui.cfg": installer/
    "https://raw.githubusercontent.com/vmware/photon/5.0/EULA.txt": installer/
EOFISO40
```


Switch to docker directory.
```
cd $HOME/repo/$RELEASE/photon-os-installer/docker
```

Actual Dockerfile for the stig-hardening-aware installer interoperable with Ph4.
```
# to debug poi:
# docker buildx build --build-context poi-helper=/home/okurth/projects/photon-os-installer .

# to use a mirror:
# sudo docker buildx build -t photon/installer --build-arg DOCKER_PROXY=harbor-repo.vmware.com/dockerhub-proxy-cache/ .

# Example run:
# sudo docker run -ti --rm --privileged -v/dev:/dev -v$(pwd):/workdir -v /home/okurth/poi/repo/:/repo poi-debug create-image -c sample_ks.yaml -v 4.0

# This Dockerfile is for Photon OS 4.0 only.
# In Photon OS 4.0 (June 2025) the stig-hardening for minimal.iso does not work.
# To make run stig-hardening for minimal iso, you cannot use the Photon OS 5.0 meccano directly.
# The following modifications are necessary:
#   1) In Photon OS 4.0 open-vmdk is missing. Hence this package has explicitly to be added during dockerfile creation.
#   2) Photon-os-installer.spec in https://github.com/vmware/photon-os-installer.git isn't maintained actually, and
#      Photon-os-installer is highly dependant on tdnf version.
# Therefore the creation of photon-os-installer for Photon OS 4.0 is on Photon OS 4.0 docker builder only.
#

# Create builder
ARG DOCKER_PROXY
FROM ${DOCKER_PROXY}library/photon:4.0-20250707 AS builder
ARG TDNF_OPTIONS
ARG TARGETARCH

RUN tdnf ${TDNF_OPTIONS} makecache && \
    tdnf ${TDNF_OPTIONS} -y update && \
    tdnf ${TDNF_OPTIONS} -y install \
    git && \
    rm -rf /var/cache/tdnf

# Clone necessary repositories inside builder
RUN cd / && git clone https://github.com/vmware/photon-os-installer.git
RUN cd / && git clone https://github.com/vmware/open-vmdk.git

# Temporary helpers to hold cloned repositories
FROM scratch AS poi-helper
COPY --from=builder /photon-os-installer /
FROM scratch AS open-vmdk-helper
COPY --from=builder /open-vmdk /

# Create poi-rpm-builder to build RPMs
ARG DOCKER_PROXY
FROM ${DOCKER_PROXY}library/photon:4.0-20250707 AS poi-rpm-builder
ARG TDNF_OPTIONS
ARG TARGETARCH
RUN tdnf ${TDNF_OPTIONS} makecache && \
    tdnf ${TDNF_OPTIONS} -y install git rpm-build python3 createrepo python3-lxml zlib-devel python3-cracklib python3-curses python3-devel python3-jc python3-pyinstaller python3-requests make open-vm-tools python3-libxml2 sed python3-PyYAML util-linux zlib
COPY build-rpms.sh /usr/bin/

# Copy cloned repositories from temporary helpers into poi-rpm-builder
COPY --from=poi-helper / /usr/src/photon/SOURCES/photon-os-installer
COPY --from=open-vmdk-helper / /usr/src/photon/SOURCES/open-vmdk
# Build RPMs
RUN cd /usr/src/photon/SOURCES/photon-os-installer && build-rpms.sh photon-os-installer
RUN cd /usr/src/photon/SOURCES/open-vmdk && build-rpms.sh open-vmdk

# final image
ARG DOCKER_PROXY
FROM ${DOCKER_PROXY}library/photon:4.0-20250707
ARG TDNF_OPTIONS
ARG TARGETARCH

RUN tdnf ${TDNF_OPTIONS} makecache && \
    tdnf ${TDNF_OPTIONS} -y update && \
    tdnf ${TDNF_OPTIONS} -y install \
    zlib tar \
    util-linux coreutils findutils gawk binutils cdrkit \
    gptfdisk grub2 \
    e2fsprogs btrfs-progs xfsprogs kpartx lvm2 dosfstools \
    createrepo rpm jq jc \
    python3-PyYAML \
    python3-rpm \
    qemu-img \
    ostree rpm-ostree \
    stig-hardening \
    $([ "${TARGETARCH}" == "amd64" ] && echo grub2-pc) && \
    rm -rf /var/cache/tdnf

RUN MKDIR /poi
COPY --from=poi-rpm-builder /usr/src/photon /poi
RUN createrepo /poi
RUN tdnf ${TDNF_OPTIONS} -y install /poi/RPMS/*/open-vmdk-*.rpm && tdnf ${TDNF_OPTIONS} -y install /poi/RPMS/*/photon-os-installer-*.rpm

COPY \
     create-image \
     create-ova \
     create-repo \
     create-azure \
     create-ostree \
     create-cherrypicks-repo \
     create-pkg \
     poi-pkglist yjson \
     /usr/bin

VOLUME /repo /workdir

# ansible needs this
ENV LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8 LANGUAGE=en_US.UTF-8

WORKDIR /workdir
```

Build the container.
```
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

