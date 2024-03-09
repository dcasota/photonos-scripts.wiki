Here a summary for how to offline upgrade Photon OS 3.0 to 5.0.

1. Setup a vanila Photon OS helper virtual machine

2. Login on the Photon OS 5.0 GA helper vm, add the repos 3.0, 4.0 and 5.0 and do a reposync. Shutdown the helper vm.

3. Add the helper vm disk to the offline 3.0 target virtual machine, and configure the local repositories.

4. Proceed the upgrade.


## Details

### Photon OS  helper virtual machine
e.g. with https://packages.vmware.com/photon/5.0/GA/ova/photon-hw15-5.0-dde71ec57.x86_64.ova
   Default settings for vhw, 2vcpu, 2gb ram, but 50GB hard disk.

### Add the repos 3.0, 4.0 and 5.0  and do a reposync

Hint: without 3.0 GA-, all iso- and debuginfo-repos

```
cat > /etc/yum.repos.d/photon-extras_3.0.repo << "EOF-extras_3.0"
[photon-extras 3.0 $basearch]
name=VMware Photon Linux Extras 3.0 ($basearch)
baseurl=https://packages.vmware.com/photon/3.0/photon_extras_3.0_$basearch
gpgkey=file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY-4096
gpgcheck=1
enabled=1
skip_if_unavailable=1
skip_md_filelists=1
EOF-extras_3.0

cat > /etc/yum.repos.d/photon-updates_3.0.repo << "EOF-updates_3.0"
[photon-updates 3.0 $basearch]
name=VMware Photon Linux 3.0 ($basearch) Updates
baseurl=https://packages.vmware.com/photon/3.0/photon_updates_3.0_$basearch
gpgkey=file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY-4096
gpgcheck=1
enabled=1
skip_if_unavailable=1
EOF-updates_3.0

cat > /etc/yum.repos.d/photon-srpms_3.0.repo << "EOF-srpms_3.0"
[photon-srpms 3.0 $basearch]
name=VMware Photon Linux 3.0 ($basearch) Source Packages
baseurl=https://packages.vmware.com/photon/3.0/photon_srpms_3.0_$basearch
gpgkey=file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY-4096
gpgcheck=1
enabled=0
skip_if_unavailable=1
skip_md_filelists=1
EOF-srpms_3.0

cat > /etc/yum.repos.d/photon-release_3.0.repo << "EOF-release_3.0"
[photon-release 3.0 $basearch]
name=VMware Photon Linux 3.0 ($basearch)
baseurl=https://packages.vmware.com/photon/3.0/photon_release_3.0_$basearch
gpgkey=file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY-4096
gpgcheck=1
enabled=1
skip_if_unavailable=1
EOF-release_3.0

cat > /etc/yum.repos.d/photon_4.0.repo << "EOF_4.0"
[photon 4.0 $basearch]
name=VMware Photon Linux 4.0 ($basearch)
baseurl=https://packages.vmware.com/photon/4.0/photon_4.0_$basearch
gpgkey=file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY-4096
gpgcheck=1
enabled=1
skip_if_unavailable=1
skip_md_filelists=1
EOF_4.0

cat > /etc/yum.repos.d/photon-extras_4.0.repo << "EOF-extras_4.0"
[photon-extras 4.0 $basearch]
name=VMware Photon Linux Extras 4.0 ($basearch)
baseurl=https://packages.vmware.com/photon/4.0/photon_extras_4.0_$basearch
gpgkey=file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY-4096
gpgcheck=1
enabled=1
skip_if_unavailable=1
skip_md_filelists=1
EOF-extras_4.0

cat > /etc/yum.repos.d/photon-updates_4.0.repo << "EOF-updates_4.0"
[photon-updates 4.0 $basearch]
name=VMware Photon Linux 4.0 ($basearch) Updates
baseurl=https://packages.vmware.com/photon/4.0/photon_updates_4.0_$basearch
gpgkey=file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY-4096
gpgcheck=1
enabled=1
skip_if_unavailable=1
EOF-updates_4.0

cat > /etc/yum.repos.d/photon-srpms_4.0.repo << "EOF-srpms_4.0"
[photon-srpms 4.0 $basearch]
name=VMware Photon Linux 4.0 ($basearch) Source Packages
baseurl=https://packages.vmware.com/photon/4.0/photon_srpms_4.0_$basearch
gpgkey=file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY-4096
gpgcheck=1
enabled=0
skip_if_unavailable=1
skip_md_filelists=1
EOF-srpms_4.0

cat > /etc/yum.repos.d/photon-release_4.0.repo << "EOF-release_4.0"
[photon-release 4.0 $basearch]
name=VMware Photon Linux 4.0 ($basearch)
baseurl=https://packages.vmware.com/photon/4.0/photon_release_4.0_$basearch
gpgkey=file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY-4096
gpgcheck=1
enabled=1
skip_if_unavailable=1
EOF-release_4.0

cat > /etc/yum.repos.d/photon_5.0.repo << "EOF_5.0"
[photon 5.0 $basearch]
name=VMware Photon Linux 5.0 ($basearch)
baseurl=https://packages.vmware.com/photon/5.0/photon_5.0_$basearch
gpgkey=file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY-4096
gpgcheck=1
enabled=1
skip_if_unavailable=1
skip_md_filelists=1
EOF_5.0

cat > /etc/yum.repos.d/photon-extras_5.0.repo << "EOF-extras_5.0"
[photon-extras 5.0 $basearch]
name=VMware Photon Linux Extras 5.0 ($basearch)
baseurl=https://packages.vmware.com/photon/5.0/photon_extras_5.0_$basearch
gpgkey=file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY-4096
gpgcheck=1
enabled=1
skip_if_unavailable=1
skip_md_filelists=1
EOF-extras_5.0

cat > /etc/yum.repos.d/photon-updates_5.0.repo << "EOF-updates_5.0"
[photon-updates 5.0 $basearch]
name=VMware Photon Linux 5.0 ($basearch) Updates
baseurl=https://packages.vmware.com/photon/5.0/photon_updates_5.0_$basearch
gpgkey=file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY-4096
gpgcheck=1
enabled=1
skip_if_unavailable=1
EOF-updates_5.0

cat > /etc/yum.repos.d/photon-srpms_5.0.repo << "EOF-srpms_5.0"
[photon-srpms 5.0 $basearch]
name=VMware Photon Linux 5.0 ($basearch) Source Packages
baseurl=https://packages.vmware.com/photon/5.0/photon_srpms_5.0_$basearch
gpgkey=file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY-4096
gpgcheck=1
enabled=0
skip_if_unavailable=1
skip_md_filelists=1
EOF-srpms_5.0

cat > /etc/yum.repos.d/photon-release_5.0.repo << "EOF-release_5.0"
[photon-release 5.0 $basearch]
name=VMware Photon Linux 5.0 ($basearch)
baseurl=https://packages.vmware.com/photon/5.0/photon_release_5.0_$basearch
gpgkey=file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY-4096
gpgcheck=1
enabled=1
skip_if_unavailable=1
EOF-release_5.0

sed -i "s/\$basearch/$HOSTTYPE/g" /etc/yum.repos.d/photon-extras_3.0.repo /etc/yum.repos.d/photon-updates_3.0.repo /etc/yum.repos.d/photon-srpms_3.0.repo /etc/yum.repos.d/photon-release_3.0.repo
sed -i "s/\$basearch/$HOSTTYPE/g" /etc/yum.repos.d/photon_4.0.repo /etc/yum.repos.d/photon-extras_4.0.repo /etc/yum.repos.d/photon-updates_4.0.repo /etc/yum.repos.d/photon-srpms_4.0.repo /etc/yum.repos.d/photon-release_4.0.repo
sed -i "s/\$basearch/$HOSTTYPE/g" /etc/yum.repos.d/photon_5.0.repo /etc/yum.repos.d/photon-extras_5.0.repo /etc/yum.repos.d/photon-updates_5.0.repo /etc/yum.repos.d/photon-srpms_5.0.repo /etc/yum.repos.d/photon-release_5.0.repo

tdnf makecache
tdnf reposync
```

### Add the helper vm disk to the offline 3.0 target virtual machine, and configure the local repositories

Check the added disk.
```
fdisk -l
```

Mount the disk.
```
mkdir /mnt/local
mount
```

Configure the local repositories.
```
cat > /etc/yum.repos.d/photon-extras_3.0.repo << "EOF-extras_3.0"
[Local photon-extras 3.0 $basearch]
name=Local VMware Photon Linux Extras 3.0 ($basearch)
baseurl=file:///mnt/local/'photon-extras 5.0 $basearch' 
enabled=1
skip_if_unavailable=1
EOF-extras_3.0

cat > /etc/yum.repos.d/photon-updates_3.0.repo << "EOF-updates_3.0"
[Local photon-updates 3.0 $basearch]
name=Local VMware Photon Linux 3.0 ($basearch) Updates
baseurl=file:///mnt/local/'photon-updates 3.0 $basearch'
enabled=1
skip_if_unavailable=1
EOF-updates_3.0

cat > /etc/yum.repos.d/photon-srpms_3.0.repo << "EOF-srpms_3.0"
[Local photon-srpms 3.0 $basearch]
name=Local VMware Photon Linux 3.0 ($basearch) Source Packages
baseurl=file:///mnt/local/'photon-srpms 3.0 $basearch'
enabled=0
skip_if_unavailable=1
EOF-srpms_3.0

cat > /etc/yum.repos.d/photon-release_3.0.repo << "EOF-release_3.0"
[Local photon-release 3.0 $basearch]
name=Local VMware Photon Linux 3.0 ($basearch)
baseurl=file:///mnt/local/'photon-release 3.0 $basearch'
enabled=1
skip_if_unavailable=1
EOF-release_3.0

cat > /etc/yum.repos.d/photon-extras_4.0.repo << "EOF-extras_4.0"
[Local photon-extras 4.0 $basearch]
name=Local VMware Photon Linux Extras 4.0 ($basearch)
baseurl=file:///mnt/local/'photon-extras 5.0 $basearch' 
enabled=1
skip_if_unavailable=1
EOF-extras_4.0

cat > /etc/yum.repos.d/photon-updates_4.0.repo << "EOF-updates_4.0"
[Local photon-updates 4.0 $basearch]
name=Local VMware Photon Linux 4.0 ($basearch) Updates
baseurl=file:///mnt/local/'photon-updates 4.0 $basearch'
enabled=1
skip_if_unavailable=1
EOF-updates_4.0

cat > /etc/yum.repos.d/photon-srpms_4.0.repo << "EOF-srpms_4.0"
[Local photon-srpms 4.0 $basearch]
name=Local VMware Photon Linux 4.0 ($basearch) Source Packages
baseurl=file:///mnt/local/'photon-srpms 4.0 $basearch'
enabled=0
skip_if_unavailable=1
EOF-srpms_4.0

cat > /etc/yum.repos.d/photon-release_4.0.repo << "EOF-release_4.0"
[Local photon-release 4.0 $basearch]
name=Local VMware Photon Linux 4.0 ($basearch)
baseurl=file:///mnt/local/'photon-release 4.0 $basearch'
enabled=1
skip_if_unavailable=1
EOF-release_4.0

cat > /etc/yum.repos.d/photon-extras_5.0.repo << "EOF-extras_5.0"
[Local photon-extras 5.0 $basearch]
name=Local VMware Photon Linux Extras 5.0 ($basearch)
baseurl=file:///mnt/local/'photon-extras 5.0 $basearch' 
enabled=1
skip_if_unavailable=1
EOF-extras_5.0

cat > /etc/yum.repos.d/photon-updates_5.0.repo << "EOF-updates_5.0"
[Local photon-updates 5.0 $basearch]
name=Local VMware Photon Linux 5.0 ($basearch) Updates
baseurl=file:///mnt/local/'photon-updates 5.0 $basearch'
enabled=1
skip_if_unavailable=1
EOF-updates_5.0

cat > /etc/yum.repos.d/photon-srpms_5.0.repo << "EOF-srpms_5.0"
[Local photon-srpms 5.0 $basearch]
name=Local VMware Photon Linux 5.0 ($basearch) Source Packages
baseurl=file:///mnt/local/'photon-srpms 5.0 $basearch'
enabled=0
skip_if_unavailable=1
EOF-srpms_5.0

cat > /etc/yum.repos.d/photon-release_5.0.repo << "EOF-release_5.0"
[Local photon-release 5.0 $basearch]
name=Local VMware Photon Linux 5.0 ($basearch)
baseurl=file:///mnt/local/'photon-release 5.0 $basearch'
enabled=1
skip_if_unavailable=1
EOF-release_5.0


sed -i "s/\$basearch/$HOSTTYPE/g" /etc/yum.repos.d/photon-extras_3.0.repo /etc/yum.repos.d/photon-updates_3.0.repo /etc/yum.repos.d/photon-srpms_3.0.repo /etc/yum.repos.d/photon-release_3.0.repo
sed -i "s/\$basearch/$HOSTTYPE/g" /etc/yum.repos.d/photon_4.0.repo /etc/yum.repos.d/photon-extras_4.0.repo /etc/yum.repos.d/photon-updates_4.0.repo /etc/yum.repos.d/photon-srpms_4.0.repo /etc/yum.repos.d/photon-release_4.0.repo
sed -i "s/\$basearch/$HOSTTYPE/g" /etc/yum.repos.d/photon_5.0.repo /etc/yum.repos.d/photon-extras_5.0.repo /etc/yum.repos.d/photon-updates_5.0.repo /etc/yum.repos.d/photon-srpms_5.0.repo /etc/yum.repos.d/photon-release_5.0.repo

tdnf makecache
tdnf reposync
```

### Proceed the upgrade

Save the status before upgrade for debug purposes.
```
cat /etc/photon-release
uname -a
systemctl list-unit-files --all 2>/dev/null
networkctl
resolvectl
iptables --list
docker container ls
ls -ll /etc/yum.repos.d/
ls -ll /etc/systemd/network
```


Remove packages which cause issues on upgrade
```
tdnf remove -y liota
```

Load and the upgrade.
```
tdnf install -y photon-upgrade
cp /usr/bin/photon-upgrade.sh /usr/bin/photon-upgrade.1
sed "s/TO_VERSION=''/TO_VERSION='5.0'/" /usr/bin/photon-upgrade.1 > /usr/bin/photon-upgrade.sh
cp /usr/bin/photon-upgrade.sh /usr/bin/photon-upgrade.1
sed "s/^remove_debuginfo_packages/# remove_debuginfo_packages/" /usr/bin/photon-upgrade.1 > /usr/bin/photon-upgrade.sh
rm /usr/bin/photon-upgrade.1
/usr/bin/photon-upgrade.sh
```

Save the status after upgrade for debug purposes.
```
cat /etc/photon-release
uname -a
systemctl list-unit-files --all 2>/dev/null
networkctl
resolvectl
iptables --list
docker container ls
ls -ll /etc/yum.repos.d/
ls -ll /etc/systemd/network
```
