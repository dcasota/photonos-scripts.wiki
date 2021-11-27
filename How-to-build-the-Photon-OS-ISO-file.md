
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

The output looks like this.
```
Sanity check for all json files...
Checking all python code is compilable...

Creating staging folder and subitems...

Pulling X toolchain RPMS from packages.vmware.com ...
Pulling toolchain RPMS...
Checking spec file: SPECS/rpm/rpm.spec
Generating the install time dependency list for all json files
skipping spec file: /etc/yum.repos.d/photon/SPECS/powershell/powershell.spec
skipping spec file: /etc/yum.repos.d/photon/SPECS/u-boot/u-boot.spec
skipping spec file: /etc/yum.repos.d/photon/SPECS/openjdk8/openjdk8_aarch64.spec
skipping spec file: /etc/yum.repos.d/photon/SPECS/dtb-raspberrypi/dtb-raspberrypi.spec
Could not find spec for dtb-raspberrypi
Could not find spec for u-boot-rpi3
Could not find spec for u-boot-rpi4
Could not find spec for u-boot
Could not find spec for createrepo
Could not find spec for linux-dtb-ls1012afrwy
rpm has zstd support
Step 1 : Building the core toolchain packages for x86_64
['filesystem', 'linux-api-headers', 'glibc', 'zlib', 'file', 'binutils', 'gmp', 'mpfr', 'mpc', 'gcc', 'pkg-config', 'ncurses', 'readline', 'bash']

The following core toolchain packages need to be built :
['filesystem', 'linux-api-headers', 'glibc', 'zlib', 'file', 'binutils', 'gmp', 'mpfr', 'mpc', 'gcc', 'pkg-config', 'ncurses', 'readline', 'bash']
Building package : filesystem
filesystem build done - RPMs : [ filesystem-1.1-4.ph4.x86_64.rpm ]

Building package : linux-api-headers
linux-api-headers build done - RPMs : [ linux-api-headers-5.10.78-1.ph4.noarch.rpm ]

Building package : glibc
glibc build done - RPMs : [ glibc-i18n-2.32-8.ph4.x86_64.rpm glibc-devel-2.32-8.ph4.x86_64.rpm glibc-2.32-8.ph4.x86_64.rpm glibc-iconv-2.32-8.ph4.x86_64.rpm glibc-lang-2.32-8.ph4.x86_64.rpm glibc-tools-2.32-8.ph4.x86_64.rpm glibc-nscd-2.32-8.ph4.x86_64.rpm glibc-debuginfo-2.32-8.ph4.x86_64.rpm ]

Building package : zlib
zlib build done - RPMs : [ zlib-1.2.11-2.ph4.x86_64.rpm zlib-debuginfo-1.2.11-2.ph4.x86_64.rpm zlib-devel-1.2.11-2.ph4.x86_64.rpm ]

Building package : file
file build done - RPMs : [ file-debuginfo-5.40-1.ph4.x86_64.rpm file-5.40-1.ph4.x86_64.rpm file-devel-5.40-1.ph4.x86_64.rpm file-libs-5.40-1.ph4.x86_64.rpm ]
```