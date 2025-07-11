
prerequisites.
```
tdnf makecache
tdnf install -y git docker docker-buildx
systemctl enable docker
systemctl start docker
# credentials
docker login
CONTAINERNAME="photon-os-installer"
```

Clean an old installation.
```
rm -rf /root/repo
docker image rm $CONTAINERNAME --force && docker system prune --force && docker image prune --force && docker container prune --force && docker volume prune --force
```

Clone photon-os-installer.
```
RELEASE="4.0"
mkdir -p $HOME/repo/$RELEASE
cd $HOME/repo/$RELEASE
git clone https://github.com/vmware/photon-os-installer
```

Switch to docker directory.
```
cd $HOME/repo/$RELEASE/photon-os-installer/docker
```

Replace the Dockerfile. This one is for the stig-hardening-aware installer interoperable with Ph4.
[Dockerfile.txt](https://github.com/user-attachments/files/21181028/Dockerfile.txt)

Build the container.
```
docker buildx build -t $CONTAINERNAME --build-context poi-helper=/root/repo/4.0/photon-os-installer .
```

Create configuration files.
```
cd $HOME/repo/4.0/photon-os-installer/examples/iso

# create iso.yaml
sudo cat <<EOFISO40 | sudo tee ./iso.yaml
function: build-iso

photon_release_version: "4.0"

packageslist_file: packages_minimal.json

initrd_pkgs_list_file: packages_installer_initrd.json

# uncomment for non-interactive install
#boot_cmdline_param: ks=minimal_ks.yaml

repo_paths:
  - https://packages.vmware.com/photon/\$releasever/photon_updates_\$releasever_\$basearch
  - /poi

# POI-in-a-container has been introduced in Photon OS 5.0. Hence, for 4.0 use the 5.0 license files, too.
iso_files:
    "https://raw.githubusercontent.com/vmware/photon/5.0/support/poi/configs/iso/sample_ks.cfg": isolinux/
    "https://raw.githubusercontent.com/vmware/photon/5.0/EULA.txt": ""
    "https://raw.githubusercontent.com/vmware/photon/5.0/NOTICE-Apachev2": ""
    "https://raw.githubusercontent.com/vmware/photon/5.0/NOTICE-GPL2.0": ""
    "https://raw.githubusercontent.com/vmware/photon/5.0/support/poi/configs/iso/open_source_license.tar.gz": ""

initrd_files:
    packages_minimal.json: installer/
    "https://raw.githubusercontent.com/vmware/photon/5.0/support/poi/configs/iso/sample_ui.cfg": installer/
    "https://raw.githubusercontent.com/vmware/photon/5.0/EULA.txt": installer/
EOFISO40

# create packages_installer_initrd.json
sudo cat <<EOFPI40I | sudo tee ./packages_installer_initrd.json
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
    "grub2-pc",
    "/poi/x86_64/photon-os-installer-2.4-1.ph4.x86_64.rpm",
    "/poi/x86_64/open-vmdk-0.3.11-1.ph4.x86_64.rpm"
  ],
  "packages_aarch64": [
    "grub2-pc"
  ]
}
EOFPI40I
```

run container interactively:
```
docker run --rm -it --privileged -v /dev:/dev -v /$HOME/repo/4.0/photon-os-installer/examples/iso:/workdir $CONTAINERNAME /bin/bash
```

Make the iso.
```
cd /$HOME/repo/4.0/photon-os-installer/examples/iso
docker run --rm --privileged -v /dev:/dev -v /$HOME/repo/4.0/photon-os-installer/examples/iso:/workdir $CONTAINERNAME photon-iso-builder -y iso.yaml
```

Setup of a vm from the iso still fails. See https://github.com/vmware/photon-os-installer/issues/35 (edited 9th July 2025).

Cleanup.
```
# cleanup old photon-iso-builder directories
rm -rf /$HOME/repo/4.0/photon-os-installer/examples/iso/photon-*
docker image rm $CONTAINERNAME --force && docker system prune --force && docker image prune --force && docker container prune --force && docker volume prune --force
```

vmdk-convert Dockerfile. [Dockerfile.txt](https://github.com/user-attachments/files/21179355/Dockerfile.txt)

## local cached repo

Optional: classic make minimal iso build with official remote sources
Insert here the classic make build process
or copy all official RPMS from https://packages.vmware.com/photon/4.0/photon_release_4.0_x86_64.
```
#!/bin/bash

# define the path
mkdir -p $HOME/4.0/stage/RPMS
cd $HOME/4.0/stage/RPMS

# Array of URLs and corresponding output directories
urls=(
    "https://packages.vmware.com/photon/4.0/photon_release_4.0_x86_64/x86_64/"
    "https://packages.vmware.com/photon/4.0/photon_release_4.0_x86_64/noarch/"
)
output_dirs=(
    "./x86_64"
    "./noarch"
)

# Check if the number of URLs matches the number of output directories
if [[ ${#urls[@]} -ne ${#output_dirs[@]} ]]; then
    echo "Error: Number of URLs (${#urls[@]}) does not match number of output directories (${#output_dirs[@]})"
    exit 1
fi

# Loop through URLs and output directories
for ((i=0; i<${#urls[@]}; i++)); do
    url="${urls[$i]}"
    output_dir="${output_dirs[$i]}"

    # Create output directory if it doesn't exist
    mkdir -p "$output_dir"

    # Fetch directory listing and extract .rpm file URLs
    echo "Processing URL: $url"
    curl -s "$url" | grep -o 'href="[^"]*\.rpm"' | sed 's/href="//' | sed 's/"//' | while read -r file; do
        # Decode %2B%2B to ++ in the filename
        decoded_file=$(echo "$file" | sed 's/%2B%2B/++/g')
        # Download the file, saving it with the decoded filename
        curl -s -o "$output_dir/$decoded_file" "$url$file"
        if [[ $? -ne 0 ]]; then
            echo "Error: Failed to download $decoded_file from $url"
            exit 1
        fi
        echo "Downloaded: $output_dir/$decoded_file"
    done

    # Check if any files were downloaded for this URL
    if ls "$output_dir"/*.rpm >/dev/null 2>&1; then
        echo "Successfully downloaded RPMs to $output_dir"
    else
        echo "Warning: No RPM files downloaded to $output_dir from $url"
    fi
done

echo "All downloads completed"
```

Copy the missing RPMS from photon_updates_4.0/RPMS/noarch.
```
cd $HOME/4.0
mkdir -p ./photon_updates_4.0/RPMS/noarch
cd ./photon_updates_4.0/RPMS/noarch
wget https://packages.vmware.com/photon/4.0/photon_updates_4.0_x86_64/noarch/stig-hardening-1.5-2.ph4.noarch.rpm
wget https://packages.vmware.com/photon/4.0/photon_updates_4.0_x86_64/noarch/grub2-theme-4.0-2.ph4.noarch.rpm
wget https://packages.vmware.com/photon/4.0/photon_updates_4.0_x86_64/noarch/python3-requests-2.26.0-5.ph4.noarch.rpm
mkdir -p ./photon_updates_4.0/RPMS/x86_64/
cd /root/4.0/photon_updates_4.0/RPMS/x86_64/
wget https://packages.vmware.com/photon/4.0/photon_updates_4.0_x86_64/x86_64/rpm-plugin-systemd-inhibit-4.16.1.3-21.ph4.x86_64.rpm
```

content of rpmdb.sqlite.
```
#!/bin/bash

# SQLite database file
db_file="/var/lib/rpm/rpmdb.sqlite"

# Check if file exists
if [[ ! -f "$db_file" ]]; then
    echo "Error: SQLite file $db_file not found"
    exit 1
fi

# Check if sqlite3 is installed
if ! command -v sqlite3 >/dev/null 2>&1; then
    echo "Error: sqlite3 command not found. Install with 'tdnf install sqlite'"
    exit 1
fi

# List all tables
echo "Tables in $db_file:"
sqlite3 "$db_file" ".tables"

# Loop through each table and display schema and data
tables=$(sqlite3 "$db_file" ".tables")
for table in $tables; do
    echo -e "\nSchema for table '$table':"
    sqlite3 "$db_file" ".schema $table"
    echo -e "\nData in table '$table':"
    sqlite3 -column -header "$db_file" "SELECT * FROM $table;"
done
```


run container interactively:
```
# cleanup old photon-iso-builder directories
rm -rf /workdir/photon-*

docker run --rm -it --privileged -v /dev:/dev -v /$HOME/4.0/photon_updates_4.0:/photon_updates_4.0 -v /$HOME/4.0/stage:/repo -v /$HOME/repo/4.0/photon-os-installer/examples/iso:/workdir $CONTAINERNAME /bin/bash
```

Run inside the interactive shell.
```
createrepo /repo
createrepo /photon_updates_4.0
```

Some remarks.
The more you use the /repo repository, adopt the yaml files to use local rpms. (todo)

The following script modifies packages_installer_40_initrd.json with the /repo path and full file name of the package.
[update_json_packages.txt](https://github.com/user-attachments/files/21180240/update_json_packages.txt)
```
mv update_json_packages.txt update_json_packages.sh
chmod a+x ./update_json_packages.sh
./update_json_packages.sh ./packages_installer_40_initrd.json
./update_json_packages.sh ./packages_minimal.json
```


Make the iso.
```
cd /$HOME/repo/4.0/photon-os-installer/examples/iso
# -v /$HOME/repo/4.0/photon-os-installer/examples/iso:/workdir : Here are all .json and .yaml files
# -v /$HOME/4.0/stage:/repo : Here is the local repository done by classic make build
docker run --rm --privileged -v /dev:/dev -v /$HOME/4.0/stage:/repo -v /$HOME/repo/4.0/photon-os-installer/examples/iso:/workdir $CONTAINERNAME photon-iso-builder -y iso_40_minimal.yaml
```