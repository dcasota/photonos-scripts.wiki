 See https://github.com/vmware/photon/issues/1532

### Is your feature request related to a problem? Please describe.

Industrial edge today embraced docker containers at factory level and are using their preferred edge connectors.

WSL2 on Windows 11 seems to become popular for developers. `wsl --list --online` shows up a list with Ubuntu, Debian, Kali, Oracle, openSUSE, SLES. WSL2 kernel, cbl-mariner, is even more similar to Photon OS because of its common history.

Please, consider support for Photon OS on WSL2 managed (install/remove/update/modify/reinstall) by VMware By Broadcom Workstation as well.



### Describe the solution you'd like

seamless Photon OS management experience [VMwareByBroadcom-/AWS-/Azure-/GCE-Hypervisor optimized, WSL2, generic]

### Describe alternatives you've considered

Actually the following x86_64 quick'n'dirty recipe serves to install photon:latest as a (unmanaged) WSL2 distro.
```
# Open a Powershell Terminal (Administrator)

dism /Online /Enable-Feature /All /FeatureName:Microsoft-Hyper-V # reboot
dism /Online /Enable-Feature /All /FeatureName:Microsoft-Windows-Subsystem-Linux # reboot
bcdedit /set hypervisorlaunchtype auto # reboot

invoke-webrequest https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe -outfile "$env:userprofile\Docker Desktop Installer.exe"
$oprocess = start-process "$env:userprofile\Docker Desktop Installer.exe" -passthru
# reboot

start-process "$env:ProgramFiles\Docker\Docker\Docker Desktop.exe"
Start-Sleep 30

docker pull photon:latest # docker pull photon release from https://hub.docker.com/_/photon/
docker run -it -d photon:latest # run container in background

# get docker container id
$ID = (docker container list --format "{{json .}}" | convertfrom-json | where-object -Property image -eq "photon:latest" | select ID).ID

docker export -o "$env:userprofile\photon.tar" $ID # docker export
docker container stop $ID # docker container stop and prune
docker container prune --force # docker container stop and prune

# As option: uninstall Windows Docker Desktop here if unneeded.

wsl --set-default-version 2 # set wsl version
wsl --import Ph5 "$env:userprofile" "$env:userprofile\photon.tar" # wsl import to a target directory e.g. $env:userprofile
wsl --set-default Ph5 # set wsl default

# configure .wslconfig . If needed, change debugConsole=true
echo "[wsl2]">"$env:userprofile\.wslconfig"
echo "nestedVirtualization=true">>"$env:userprofile\.wslconfig"
echo "debugConsole=false">>"$env:userprofile\.wslconfig"
echo "localhostforwarding=true">>"$env:userprofile\.wslconfig"
echo "guiApplications = true # needed to start properly user-runtime-dir@0.service ">>"$env:userprofile\.wslconfig"

# start and login as root
wsl -u root -e /bin/bash # Keep calm as it starts with "ERROR: UtilTranslatePathList". time settings will fix this.
```

With the first boot, configure the following steps.
```
# https://forums.developer.nvidia.com/t/wsl2-libcuda-so-and-libcuda-so-1-should-be-symlink/236301
cd /usr/lib/wsl/lib
rm libcuda.so libcuda.so.1
ln -s libcuda.so.1.1 libcuda.so.1
ln -s libcuda.so.1 libcuda.so
ldconfig

# This snippet solves the issue "ERROR: UtilTranslatePathList".
# ntpd does not work yet in WSL2 because systemd isn't the booted init system.
tdnf install -y ntp iptables tzdata
iptables -A INPUT -i eth0 -p udp --dport 123 -j ACCEPT
iptables-save >/etc/systemd/scripts/ip4save
ip6tables-save >/etc/systemd/scripts/ip6save
ZONEINFO="Europe/Zurich"
set $ZONEINFO timezone
ln -sf /usr/share/zoneinfo/$ZONEINFO /etc/localtime
ntpdate -u pool.ntp.org
hwclock --systohc --localtime

# install dbus as prerequisite to use systemd on boot
tdnf install -y sudo dbus-user-session systemd-udev

# this is a preparation to run Photon OS on WSL2 with a user. In addition, the user is used for docker rootless.
ROOTLESS_USER="localuser"
uid="524288"
useradd $ROOTLESS_USER --uid $uid -m -g users -G sudo,wheel
echo "$ROOTLESS_USER:$uid:65536" >> /etc/subuid # systemd-managed https://rootlesscontaine.rs/getting-started/common/subuid/
echo "$ROOTLESS_USER:$uid:65536" >> /etc/subgid
echo "kernel.unprivileged_userns_clone = 1" >> /etc/sysctl.d/50-rootless.conf
chmod 644 /etc/subuid /etc/subgid /etc/sysctl.d/50-rootless.conf

mkdir -p /run/user/0 # seems a wsl2 bug
mkdir -p /run/user/$uid # seems a wsl2 bug

# /etc/wsl.conf contains the configuration to run Photon OS on WSL2 and to boot as systemd. 
# In addition, to boot systemd it seems to be necessary to preserve the dhcp address as static ip with no new resolv.conf.
echo "[user]"> /etc/wsl.conf
echo "default = $ROOTLESS_USER">> /etc/wsl.conf
echo "">> /etc/wsl.conf
echo "[boot]">> /etc/wsl.conf
echo "systemd=true">> /etc/wsl.conf
echo "">> /etc/wsl.conf
echo "[network]">> /etc/wsl.conf
echo "generateResolvConf = false">> /etc/wsl.conf

# install docker, also docker-rootless
tdnf install -y runc containerd shadow fuse slirp4netns libslirp docker docker-rootless usbutils pciutils
systemctl disable docker # disable docker first to not conflict with system services

# preserve the dhcp address as static ip
IPADDRESS=`ifconfig -S | grep eth0 | awk '{print $2}'`
NAMESERVER=`cat /etc/resolv.conf | grep nameserver | awk '{print $2}'`
echo "[Match]"> /etc/systemd/network/10-static-en.network
echo "Name=eth0">> /etc/systemd/network/10-static-en.network
echo "[Network]">> /etc/systemd/network/10-static-en.network
echo "Address=$IPADDRESS">> /etc/systemd/network/10-static-en.network
echo "Gateway=$NAMESERVER">> /etc/systemd/network/10-static-en.network
echo "DNS=$NAMESERVER">> /etc/systemd/network/10-static-en.network

# change password of localuser
passwd $ROOTLESS_USER

exit
```

Shutdown Photon OS on WSL2, restart and login as localuser.
```
wsl --shutdown
wsl -u localuser -e /bin/bash
```

start ntpd and docker.
```
sudo systemctl list-jobs # should be empty. no queued jobs
sudo systemctl enable ntpd
sudo systemctl start ntpd
sudo systemctl enable docker
sudo systemctl start docker

sudo docker run -it hello-world # check docker functionality
```



### Additional context

#### ISSUE: simply starting wsl does not login localuser.
  Didn't find the cause. Use `wsl -u localuser -e /bin/bash` as workaround.

#### ISSUE: docker-rootless fails.
  The setup above should be ready to allow docker-rootless, however it fails. See steps below.

- Login as localuser.
  ```
  wsl -u localuser -e /bin/bash
  ```

- Finish rootless setup.
  ```
  /usr/bin/dockerd-rootless-setuptool.sh install --skip-iptables # retry if it doesn't work the first time. docker daemon must be up and running.
  
  ROOTLESS_USER=localuser # same user as above.
  echo "export PATH=/usr/bin:\$PATH" >> $HOME/.bashrc
  echo export DOCKER_HOST=unix:///run/user/$ROOTLESS_USER/docker.sock >> $HOME/.bashrc
  
  docker run -it hello-world # does not work. docker daemon not detected
  ```

#### ISSUE: How to avoid check connection?
  The debug log shows that on each boot there is a sort of connection test.
  I do not understand how to configure -> https://learn.microsoft.com/en-us/windows-server/networking/ncsi/ncsi-frequently-asked-questions#does-linux-have-its-own-ncsi
  ```
  CheckConnection: resolving the name www.msftconnecttest.com [AF_INET]
  CheckConnection: connecting to 80.67.82.217
  CheckConnection: resolving the name www.msftconnecttest.com [AF_INET6]
  Exception: CheckConnection: getaddrinfo() failed: -2
  CheckConnection: arming select for 5 seconds
  CheckConnection: v4 succeeded
  CheckConnection: returning v4 (1) v6 (2)
  LxGnsMessageConnectTestRequest (destination: www.msftconnecttest.com) returning: 0x20001
  GNS: Processing Next Message Successful (0x20001)
  Returning LxGnsMessageResult [131073 - ]
  ```

#### ISSUE: dmesg and journalctl show a few error messages.
PCI (not supported), hv_vmbus (unknown guid), libcuda.so.1 (not asymbolic link), dxgk (dxgkio_query_adapter_info: Ioctl failed: -22), potentially unexpected fatal signal 11,systemd-coredump (Failed to connect to coredump service: No such file or directory), usr/lib/udev/rules.d/60-block-scheduler.rules (Failed to write ATTR), etc/udev/rules.d/60-ioschedulers.rules (Failed to write ATTR), proc/sys/fs/binfmt_misc/WSLInterop-late (Permission denied), iptables (Module nf_conntrack not found in directory /lib/modules/5.15.133.1-microsoft-standard-WSL2, Module xt_LOG not found in directory /lib/modules/5.15.133.1-microsoft-standard-WSL2), Kernel reports TIME_ERROR: 0x41 (Clock Unsynchronized), ...
[dmesg.txt](https://github.com/vmware/photon/files/13855505/dmesg.txt)
[journal.txt](https://github.com/vmware/photon/files/13855507/journal.txt)

#### OPTION: Enable Docker Desktop WSL2 integration with Photon OS 
  In Docker Desktop > Settings > Resources > WSL integration > Enable integration with additional distros: Ph5 > Apply & restart

#### How to use Photon OS kernel?
How to use Photon OS kernel instead of cbl mariner as default ? (and not only the dockerized Photon OS distro.)

#### OPTION: Cleanup Photon OS on WSL2

  Run the following powershell commands.
  ```
  wsl --shutdown
  wsl --unregister Ph5
  rm "$env:userprofile\.wslconfig"
  ```