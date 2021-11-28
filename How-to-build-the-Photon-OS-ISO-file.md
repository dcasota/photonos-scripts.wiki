
1. Install Photon OS 3.0 (eg. on Azure photon-azure-3.0-9355405.vhd)
2. Use the latest photon-os-installer: run the following script to install photon-os-installer and to run ```make image```


```
if [ `cat /etc/yum.repos.d/photon.repo | grep -o "packages.vmware.com/photon" | wc -l` -eq 0 ]; then
	cd /etc/yum.repos.d/
	sudo sed -i 's/dl.bintray.com\/vmware/packages.vmware.com\/photon\/$releasever/g' photon.repo photon-updates.repo photon-extras.repo photon-debuginfo.repo
fi
# run distro-sync as first test if the make image is broken
sudo tdnf distro-sync -y
sudo tdnf install -y kpartx git bc build-essential createrepo_c texinfo wget python3-pip
sudo pip3 install docker==2.3.0
cd /
# use latest photon-os-installer
sudo pip3 install git+https://github.com/vmware/photon-os-installer.git
# specify the photon os branch
sudo git clone -b 4.0 https://github.com/vmware/photon.git
sudo sh -c "cd /photon; sudo make -j$((`nproc`+1)) image IMG_NAME=iso"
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

Building package : binutils
binutils build done - RPMs : [ binutils-2.35-2.ph4.x86_64.rpm binutils-devel-2.35-2.ph4.x86_64.rpm binutils-libs-2.35-2.ph4.x86_64.rpm binutils-debuginfo-2.35-2.ph4.x86_64.rpm ]

Building package : gmp
gmp build done - RPMs : [ gmp-6.2.1-1.ph4.x86_64.rpm gmp-devel-6.2.1-1.ph4.x86_64.rpm gmp-debuginfo-6.2.1-1.ph4.x86_64.rpm ]

Building package : mpfr
mpfr build done - RPMs : [ mpfr-4.1.0-1.ph4.x86_64.rpm mpfr-devel-4.1.0-1.ph4.x86_64.rpm mpfr-debuginfo-4.1.0-1.ph4.x86_64.rpm ]

Building package : mpc
mpc build done - RPMs : [ mpc-1.2.1-1.ph4.x86_64.rpm mpc-debuginfo-1.2.1-1.ph4.x86_64.rpm ]

Building package : gcc
gcc build done - RPMs : [ gcc-10.2.0-1.ph4.x86_64.rpm gfortran-10.2.0-1.ph4.x86_64.rpm libstdc++-devel-10.2.0-1.ph4.x86_64.rpm libstdc++-10.2.0-1.ph4.x86_64.rpm libgomp-devel-10.2.0-1.ph4.x86_64.rpm libgomp-10.2.0-1.ph4.x86_64.rpm libgcc-10.2.0-1.ph4.x86_64.rpm libgcc-atomic-10.2.0-1.ph4.x86_64.rpm libgcc-devel-10.2.0-1.ph4.x86_64.rpm gcc-debuginfo-10.2.0-1.ph4.x86_64.rpm ]

Building package : pkg-config
pkg-config build done - RPMs : [ pkg-config-0.29.2-3.ph4.x86_64.rpm pkg-config-debuginfo-0.29.2-3.ph4.x86_64.rpm ]

Building package : ncurses
ncurses build done - RPMs : [ ncurses-debuginfo-6.2-3.ph4.x86_64.rpm ncurses-devel-6.2-3.ph4.x86_64.rpm ncurses-terminfo-6.2-3.ph4.x86_64.rpm ncurses-libs-6.2-3.ph4.x86_64.rpm ncurses-compat-6.2-3.ph4.x86_64.rpmncurses-6.2-3.ph4.x86_64.rpm ]

Building package : readline
readline build done - RPMs : [ readline-debuginfo-7.0-3.ph4.x86_64.rpm readline-7.0-3.ph4.x86_64.rpm readline-devel-7.0-3.ph4.x86_64.rpm ]

Building package : bash
bash build done - RPMs : [ bash-5.0-2.ph4.x86_64.rpm bash-lang-5.0-2.ph4.x86_64.rpm bash-debuginfo-5.0-2.ph4.x86_64.rpm bash-devel-5.0-2.ph4.x86_64.rpm bash-docs-5.0-2.ph4.x86_64.rpm ]

---------------------------------------------

Step 2 : Building stage 2 of the toolchain...
['filesystem', 'linux-api-headers', 'glibc', 'zlib', 'file', 'binutils', 'gmp', 'mpfr', 'mpc', 'gcc', 'pkg-config', 'ncurses', 'bash', 'bzip2', 'sed', 'procps-ng', 'coreutils', 'm4', 'grep', 'readline', 'diffutils', 'gawk', 'findutils', 'gettext', 'gzip', 'make', 'patch', 'util-linux', 'tar', 'xz', 'libtool', 'flex', 'bison', 'popt', 'nspr', 'sqlite', 'nss', 'elfutils', 'expat', 'libffi', 'libpipeline', 'gdbm', 'perl', 'texinfo', 'autoconf', 'automake', 'openssl', 'zstd', 'libdb', 'libgpg-error', 'libgcrypt', 'rpm']

List of packages yet to be built...
{'libffi-3.3', 'python3-3.9.1', 'diffutils-3.7', 'ca-certificates-20210429', 'gzip-1.10', 'libssh2-1.9.0', 'ninja-build-1.10.2', 'libxml2-2.9.12', 'libtool-2.4.6', 'attr-2.5.1', 'XML-Parser-2.46', 'elfutils-0.183', 'libselinux-3.2', 'perl-Perl4-CoreLibs-0.004', 'libsepol-3.2', 'libgcrypt-1.9.3', 'unzip-6.0', 'dbus-1.13.18', 'autoconf-2.71', 'kbd-2.3.0', 'kmod-28', 'procps-ng-3.3.16', 'krb5-1.17.2', 'texinfo-6.5', 'libmicrohttpd-0.9.73', 'docbook-xml-4.5', 'automake-1.16.1', 'libunistring-0.9.10', 'libarchive-3.5.1', 'flex-2.6.4', 'libgpg-error-1.42', 'cracklib-2.9.7', 'gnutls-3.7.1', 'sed-4.8', 'libdb-5.3.28', 'coreutils-8.32','sqlite-3.35.5', 'intltool-0.51.0', 'make-4.3', 'itstool-2.0.6', 'libseccomp-2.5.1', 'gperf-3.1', 'cpio-2.13', 'bison-3.7.6', 'nss-3.66', 'libtasn1-4.16.0', 'tar-1.34', 'python3-markupsafe-1.1.1', 'cython3-0.29.23', 'glib-2.69.0', 'lz4-1.9.3', 'libxslt-1.1.34', 'grep-3.6', 'perl-Module-Build-0.4231', 'perl-5.30.1', 'gawk-5.1.0', 'systemd-249.2', 'findutils-4.8.0', 'python3-Pygments-2.9.0', 'e2fsprogs-1.46.2', 'swig-4.0.2', 'guile-2.2.7', 'Linux-PAM-1.5.1', 'autogen-5.18.16', 'gtk-doc-1.33.2', 'libmetalink-0.1.3', 'autoconf-2.13', 'python3-lxml-4.6.1', 'which-2.21', 'libpwquality-1.4.4', 'cmake-3.18.3', 'libpipeline-1.5.3', 'meson-0.59.0', 'util-linux-2.36', 'bzip2-1.0.8', 'python3-jinja2-2.11.2', 'curl-7.77.0', 'docbook-xsl-1.79.1', 'zstd-1.4.5', 'zip-3.0', 'libcap-2.49', 'expat-2.3.0', 'nspr-4.30', 'xz-5.2.5', 'lua-5.4.3', 'pcre-8.44', 'nettle-3.7.3', 'rpm-4.16.1.3', 'openssl-3.0.0', 'shadow-4.8.1', 'gc-8.0.4', 'm4-1.4.18', 'gtest-1.10.0', 'popt-1.16', 'gettext-0.21', 'check-0.15.2', 'acl-2.3.1', 'gdbm-1.19', 'patch-2.7.6'}

Building package : libunistring
libunistring build done - RPMs : [ libunistring-0.9.10-1.ph4.x86_64.rpm libunistring-devel-0.9.10-1.ph4.x86_64.rpm libunistring-debuginfo-0.9.10-1.ph4.x86_64.rpm ]

Building package : gc
gc build done - RPMs : [ gc-8.0.4-1.ph4.x86_64.rpm gc-devel-8.0.4-1.ph4.x86_64.rpm gc-debuginfo-8.0.4-1.ph4.x86_64.rpm ]

Building package : libffi
libffi build done - RPMs : [ libffi-3.3-1.ph4.x86_64.rpm libffi-devel-3.3-1.ph4.x86_64.rpm libffi-debuginfo-3.3-1.ph4.x86_64.rpm ]

Building package : libtool
libtool build done - RPMs : [ libltdl-devel-2.4.6-3.ph4.x86_64.rpm libtool-2.4.6-3.ph4.x86_64.rpm libltdl-2.4.6-3.ph4.x86_64.rpm libtool-debuginfo-2.4.6-3.ph4.x86_64.rpm ]

Building package : bzip2
bzip2 build done - RPMs : [ bzip2-debuginfo-1.0.8-4.ph4.x86_64.rpm bzip2-1.0.8-4.ph4.x86_64.rpm bzip2-libs-1.0.8-4.ph4.x86_64.rpm bzip2-devel-1.0.8-4.ph4.x86_64.rpm ]

Building package : gdbm
gdbm build done - RPMs : [ gdbm-1.19-1.ph4.x86_64.rpm gdbm-lang-1.19-1.ph4.x86_64.rpm gdbm-devel-1.19-1.ph4.x86_64.rpm gdbm-debuginfo-1.19-1.ph4.x86_64.rpm ]

Building package : coreutils
coreutils build done - RPMs : [ coreutils-lang-8.32-3.ph4.x86_64.rpm coreutils-8.32-3.ph4.x86_64.rpm coreutils-debuginfo-8.32-3.ph4.x86_64.rpm ]

Building package : util-linux
util-linux build done - RPMs : [ util-linux-lang-2.36-3.ph4.x86_64.rpm util-linux-2.36-3.ph4.x86_64.rpm util-linux-libs-2.36-3.ph4.x86_64.rpm util-linux-devel-2.36-3.ph4.x86_64.rpm util-linux-debuginfo-2.36-3.ph4.x86_64.rpm ]

Building package : which
which build done - RPMs : [ which-2.21-6.ph4.x86_64.rpm which-debuginfo-2.21-6.ph4.x86_64.rpm ]

Building package : grep
grep build done - RPMs : [ grep-lang-3.6-1.ph4.x86_64.rpm grep-3.6-1.ph4.x86_64.rpm grep-debuginfo-3.6-1.ph4.x86_64.rpm ]

Building package : sqlite
sqlite build done - RPMs : [ sqlite-3.35.5-1.ph4.x86_64.rpm sqlite-libs-3.35.5-1.ph4.x86_64.rpm sqlite-devel-3.35.5-1.ph4.x86_64.rpm sqlite-debuginfo-3.35.5-1.ph4.x86_64.rpm ]

Building package : expat
expat build done - RPMs : [ expat-libs-2.3.0-1.ph4.x86_64.rpm expat-devel-2.3.0-1.ph4.x86_64.rpm expat-docs-2.3.0-1.ph4.x86_64.rpm expat-2.3.0-1.ph4.x86_64.rpm expat-debuginfo-2.3.0-1.ph4.x86_64.rpm ]

Building package : libtasn1
libtasn1 build done - RPMs : [ libtasn1-devel-4.16.0-1.ph4.x86_64.rpm libtasn1-4.16.0-1.ph4.x86_64.rpm libtasn1-debuginfo-4.16.0-1.ph4.x86_64.rpm ]

Building package : nettle
nettle build done - RPMs : [ nettle-3.7.3-1.ph4.x86_64.rpm nettle-debuginfo-3.7.3-1.ph4.x86_64.rpm nettle-devel-3.7.3-1.ph4.x86_64.rpm ]

Building package : xz
xz build done - RPMs : [ xz-devel-5.2.5-1.ph4.x86_64.rpm xz-lang-5.2.5-1.ph4.x86_64.rpm xz-5.2.5-1.ph4.x86_64.rpm xz-libs-5.2.5-1.ph4.x86_64.rpm xz-debuginfo-5.2.5-1.ph4.x86_64.rpm ]

Building package : gettext
gettext build done - RPMs : [ gettext-0.21-2.ph4.x86_64.rpm gettext-debuginfo-0.21-2.ph4.x86_64.rpm ]

Building package : zstd
zstd build done - RPMs : [ zstd-1.4.5-2.ph4.x86_64.rpm zstd-libs-1.4.5-2.ph4.x86_64.rpm zstd-debuginfo-1.4.5-2.ph4.x86_64.rpm zstd-devel-1.4.5-2.ph4.x86_64.rpm ]

Building package : libgpg-error
libgpg-error build done - RPMs : [ libgpg-error-lang-1.42-1.ph4.x86_64.rpm libgpg-error-devel-1.42-1.ph4.x86_64.rpm libgpg-error-1.42-1.ph4.x86_64.rpm libgpg-error-debuginfo-1.42-1.ph4.x86_64.rpm ]

Building package : m4
m4 build done - RPMs : [ m4-1.4.18-3.ph4.x86_64.rpm m4-debuginfo-1.4.18-3.ph4.x86_64.rpm ]

Building package : make
make build done - RPMs : [ make-4.3-2.ph4.x86_64.rpm make-debuginfo-4.3-2.ph4.x86_64.rpm ]

Building package : unzip
unzip build done - RPMs : [ unzip-6.0-14.ph4.x86_64.rpm unzip-debuginfo-6.0-14.ph4.x86_64.rpm ]

Building package : zip
zip build done - RPMs : [ zip-debuginfo-3.0-3.ph4.x86_64.rpm zip-3.0-3.ph4.x86_64.rpm ]

Building package : gawk
gawk build done - RPMs : [ gawk-5.1.0-1.ph4.x86_64.rpm gawk-debuginfo-5.1.0-1.ph4.x86_64.rpm ]

Building package : libsepol
libsepol build done - RPMs : [ libsepol-3.2-1.ph4.x86_64.rpm libsepol-debuginfo-3.2-1.ph4.x86_64.rpm libsepol-utils-3.2-1.ph4.x86_64.rpm libsepol-devel-3.2-1.ph4.x86_64.rpm ]

Building package : attr
attr build done - RPMs : [ attr-2.5.1-1.ph4.x86_64.rpm attr-debuginfo-2.5.1-1.ph4.x86_64.rpm attr-devel-2.5.1-1.ph4.x86_64.rpm attr-lang-2.5.1-1.ph4.x86_64.rpm ]

Building package : gperf
gperf build done - RPMs : [ gperf-debuginfo-3.1-2.ph4.x86_64.rpm gperf-3.1-2.ph4.x86_64.rpm ]

Building package : libcap
libcap build done - RPMs : [ libcap-2.49-1.ph4.x86_64.rpm libcap-devel-2.49-1.ph4.x86_64.rpm libcap-debuginfo-2.49-1.ph4.x86_64.rpm ]

Building package : lz4
lz4 build done - RPMs : [ lz4-devel-1.9.3-1.ph4.x86_64.rpm lz4-1.9.3-1.ph4.x86_64.rpm lz4-debuginfo-1.9.3-1.ph4.x86_64.rpm ]

Building package : nspr
nspr build done - RPMs : [ nspr-devel-4.30-1.ph4.x86_64.rpm nspr-4.30-1.ph4.x86_64.rpm nspr-debuginfo-4.30-1.ph4.x86_64.rpm ]

Building package : libdb
libdb build done - RPMs : [ libdb-5.3.28-2.ph4.x86_64.rpm libdb-devel-5.3.28-2.ph4.x86_64.rpm libdb-debuginfo-5.3.28-2.ph4.x86_64.rpm libdb-docs-5.3.28-2.ph4.x86_64.rpm ]

Building package : sed
sed build done - RPMs : [ sed-lang-4.8-1.ph4.x86_64.rpm sed-4.8-1.ph4.x86_64.rpm sed-debuginfo-4.8-1.ph4.x86_64.rpm ]

Building package : lua
lua build done - RPMs : [ lua-debuginfo-5.4.3-2.ph4.x86_64.rpm lua-devel-5.4.3-2.ph4.x86_64.rpm lua-5.4.3-2.ph4.x86_64.rpm ]

Building package : popt
popt build done - RPMs : [ popt-devel-1.16-5.ph4.x86_64.rpm popt-lang-1.16-5.ph4.x86_64.rpm popt-debuginfo-1.16-5.ph4.x86_64.rpm popt-1.16-5.ph4.x86_64.rpm ]

Building package : findutils
findutils build done - RPMs : [ findutils-lang-4.8.0-1.ph4.x86_64.rpm findutils-4.8.0-1.ph4.x86_64.rpm findutils-debuginfo-4.8.0-1.ph4.x86_64.rpm ]

Building package : tar
tar build done - RPMs : [ tar-1.34-1.ph4.x86_64.rpm tar-debuginfo-1.34-1.ph4.x86_64.rpm ]

Building package : gzip
gzip build done - RPMs : [ gzip-1.10-1.ph4.x86_64.rpm gzip-debuginfo-1.10-1.ph4.x86_64.rpm ]

Building package : libpipeline
libpipeline build done - RPMs : [ libpipeline-1.5.3-1.ph4.x86_64.rpm libpipeline-devel-1.5.3-1.ph4.x86_64.rpm libpipeline-debuginfo-1.5.3-1.ph4.x86_64.rpm ]

Building package : patch
patch build done - RPMs : [ patch-2.7.6-5.ph4.x86_64.rpm patch-debuginfo-2.7.6-5.ph4.x86_64.rpm ]

Building package : procps-ng
procps-ng build done - RPMs : [ procps-ng-3.3.16-1.ph4.x86_64.rpm procps-ng-lang-3.3.16-1.ph4.x86_64.rpm procps-ng-devel-3.3.16-1.ph4.x86_64.rpm procps-ng-debuginfo-3.3.16-1.ph4.x86_64.rpm ]

Building package : guile
guile build done - RPMs : [ guile-debuginfo-2.2.7-1.ph4.x86_64.rpm guile-devel-2.2.7-1.ph4.x86_64.rpm guile-2.2.7-1.ph4.x86_64.rpm ]

Building package : perl
perl build done - RPMs : [ perl-debuginfo-5.30.1-3.ph4.x86_64.rpm perl-5.30.1-3.ph4.x86_64.rpm ]

Building package : openssl
```
[...]
