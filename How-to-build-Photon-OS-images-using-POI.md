
```
# test script

# prerequisites
tdnf install -y git docker docker-buildx
systemctl enable docker
systemctl start docker

# classic make minimal iso build with official remote sources
# Insert here the classic make build process

# poi-in-a-container-based minimal iso build with official remote sources of Photon OS 4.0
# credentials
docker login
mkdir -p $HOME/repo/4.0
git clone -b 4.0 https://github.com/vmware/photon $HOME/repo/4.0
cd $HOME/repo/4.0
git clone https://github.com/vmware/photon-os-installer
cd $HOME/repo/4.0/photon-os-installer/docker
# precreated installer with stig-hardening-aware installer
docker buildx build -t photon/installer --build-arg projects.packages.broadcom.com/photon/installer/ob-23999758 .
docker buildx build --build-context poi-helper=$HOME/repo/4.0/photon-os-installer -t poi .
cd $HOME/repo/4.0/photon-os-installer/examples/iso

# create packages_minimal_40.json
sudo cat <<EOFPkgMinimal40 | sudo tee ./packages_minimal_40.json
{
    "packages": [
        "Linux-PAM","bc","bridge-utils", "bzip2","cpio",
        "docker","e2fsprogs","file",
        "filesystem","findutils","gdbm","grep","grub2-efi-image",
        "grub2-theme","gzip","iana-etc","iproute2","iptables",
        "iputils","net-tools","open-vm-tools",
        "openssh","photon-release","photon-repos",
        "procps-ng","rpm","rpm-plugin-systemd-inhibit","sed",
        "systemd","systemd-libs","systemd-pam","systemd-rpm-macros",
        "systemd-udev","tdnf","tzdata","util-linux","vim","which",
        "linux",
        "initramfs",
        "less",
        "sudo",
        "lvm2"
    ]
}
EOFPkgMinimal40

# create packages_installer_40_initrd.json
sudo cat <<EOFInstaller40Initrd | sudo tee ./packages_installer_40_initrd.json
{
  "packages": [
    "Linux-PAM",
    "attr",
    "bash",
    "btrfs-progs",
    "bzip2",
    "coreutils",
    "cpio",
    "cracklib",
    "cracklib-dicts",
    "curl",
    "dbus",
    "dosfstools",
    "dracut",
    "e2fsprogs",
    "efibootmgr",
    "efivar",
    "expat",
    "file",
    "filesystem",
    "findutils",
    "glib",
    "glibc",
    "gmp",
    "gptfdisk",
    "grep",
    "grub2",
    "grub2-efi",
    "grub2-efi-image",
    "grub2-theme",
    "gzip",
    "haveged",
    "libcap",
    "libffi",
    "libgcc",
    "libstdc++",
    "linux",
    "lua",
    "lvm2",
    "ncurses",
    "ncurses-terminfo",
    "nspr",
    "nss",
    "open-vm-tools",
    "ostree",
    "ostree-grub2",
    "ostree-libs",
    "photon-os-installer",
    "pcre",
    "popt",
    "python3",
    "python3",
    "python3-cracklib",
    "python3-curses",
    "python3-libs",
    "python3-requests",
    "readline",
    "rpm",
    "sed",
    "shadow",
    "sqlite",
    "stig-hardening",
    "systemd",
    "systemd-libs",
    "systemd-pam",
    "systemd-udev",
    "tar",
    "tdnf",
    "util-linux",
    "xfsprogs",
    "xz",
    "zlib"
  ],
  "packages_x86_64": [
    "grub2-pc"
  ],
  "packages_aarch64": [
    "grub2-pc"
  ]
}
EOFInstaller40Initrd

# create packages_40_custom.json
sudo cat <<EOFPkg40custom | sudo tee ./packages_40_custom.json
{
 "packages": [
    "Linux-PAM",
    "attr",
    "bash",
    "bc",
    "bridge-utils",
    "btrfs-progs",
    "bzip2",
    "coreutils",
    "cpio",
    "cracklib",
    "cracklib-dicts",
    "curl",
    "dbus",
    "docker",
    "dosfstools",
    "dracut",
    "e2fsprogs",
    "efibootmgr",
    "efivar",
    "expat",
    "file",
    "filesystem",
    "findutils",
    "gdbm",
    "glib",
    "glibc",
    "gmp",
    "gptfdisk",
    "grep",
    "grub2",
    "grub2-efi",
    "grub2-efi-image",
    "grub2-theme",
    "gzip",
    "haveged",
    "iana-etc",
    "initramfs",
    "iproute2",
    "iptables",
    "iputils",
    "less",
    "libcap",
    "libffi",
    "libgcc",
    "libstdc++",
    "linux",
    "lua",
    "lvm2",
    "net-tools",
    "ncurses",
    "ncurses-terminfo",
    "nspr",
    "nss",
    "openssh",
    "open-vm-tools",
    "ostree",
    "ostree-grub2",
    "ostree-libs",
    "pcre",
    "photon-os-installer",
    "photon-release",
    "photon-repos",
    "popt",
    "procps-ng",
    "python3",
    "python3",
    "python3-cracklib",
    "python3-curses",
    "python3-libs",
    "python3-requests",
    "readline",
    "rpm",
    "rpm-plugin-systemd-inhibit",
    "sed",
    "shadow",
    "sqlite",
    "stig-hardening",
    "sudo",
    "systemd",
    "systemd-libs",
    "systemd-pam",
    "systemd-rpm-macros",
    "systemd-udev",
    "tar",
    "tdnf",
    "tzdata",
    "util-linux",
    "vim",
    "which",
    "xfsprogs",
    "xz",
    "zlib"
  ]
}
EOFPkg40custom

# create iso_40.yaml
sudo cat <<EOFISO40 | sudo tee ./iso_40.yaml
function: build-iso

photon_release_version: "4.0"

packageslist_file: packages_minimal_40.json

initrd_pkgs_list_file: packages_installer_40_initrd.json

# uncomment for non-interactive install
#boot_cmdline_param: ks=minimal_ks.yaml

repo_paths:
  - /4.0/stage/RPMS
  - /poi
  
# The Github repository for Photon OS 4.0 does not include the 5.0 poi components. Components from version 5.0 are being used instead.
iso_files:
    "https://raw.githubusercontent.com/vmware/photon/5.0/support/poi/configs/iso/sample_ks.cfg": isolinux/
    /4.0/EULA.txt: ""
    /4.0/NOTICE-Apachev2: ""
    /4.0/NOTICE-GPL2.0: ""
    "https://raw.githubusercontent.com/vmware/photon/5.0/support/poi/configs/iso/open_source_license.tar.gz": ""

initrd_files:
    packages_40_custom.json: installer/
    "https://raw.githubusercontent.com/vmware/photon/5.0/support/poi/configs/iso/sample_ui.cfg": installer/
    /4.0/EULA.txt: installer/
EOFISO40


docker run --rm --privileged -v/dev:/dev -v/$HOME/repo/4.0/photon-os-installer/examples/iso:/workdir -v /$HOME/repo/4.0:/repo photon/installer photon-iso-builder -y iso_40.yaml
```
