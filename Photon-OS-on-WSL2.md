To make run various Nvidia tutorials directly on a user laptop, the idea came up to use Photon OS on WSL2. The initiative has been specified at https://github.com/vmware/photon/issues/1532. The following content is a url content copy.

### Is your feature request related to a problem? Please describe.

Industrial edge today embraced docker containers at factory level and are using their preferred edge connectors.

WSL2 on Windows 11 seems to become popular for developers. `wsl --list --online` shows up a list with Ubuntu, Debian, Kali, Oracle, openSUSE, SLES. WSL2 kernel, cbl-mariner, is even more similar to Photon OS because of its common history.

Please, consider support for Photon OS on WSL2 managed (install/remove/update/modify/reinstall) by VMware By Broadcom Workstation as well.



### Describe the solution you'd like

Seamless Photon OS management experience [VMwareByBroadcom-/AWS-/Azure-/GCE-Hypervisor optimized, WSL2, generic]

### Describe alternatives you've considered

1) Ensure WSL2 is installed and configured. Here a recipe to accomplish the installation.
    ```
    # Open a Powershell Terminal (Administrator) 
    dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
    # dism /Online /Enable-Feature /All /FeatureName:Microsoft-Hyper-V /norestart
    dism /Online /Enable-Feature /All /FeatureName:Microsoft-Windows-Subsystem-Linux
    bcdedit /set hypervisorlaunchtype auto
    # reboot
    ```
    After the reboot, open a Powershell Terminal (Administrator).
    ```
    wsl --install
    ```

2) Install Docker Desktop to make use of it importing Photon OS docker in WSL2
    ```
    invoke-webrequest https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe -outfile "$env:userprofile\Docker Desktop Installer.exe"
    $oprocess = start-process "$env:userprofile\Docker Desktop Installer.exe" -passthru
    # reboot
    ```

3) Prepare Photon OS docker container 
    ```    
    start-process "$env:ProgramFiles\Docker\Docker\Docker Desktop.exe"
    Start-Sleep 30
    
    docker pull photon:latest # docker pull photon release from https://hub.docker.com/_/photon/
    docker run -it -d photon:latest # run container in background
    
    # get docker container id
    $ID = (docker container list --format "{{json .}}" | convertfrom-json | where-object -Property image -eq "photon:latest" | select ID).ID
    if ( $ID -eq "" )
    {
      echo "Error occurred."
      pause
    }
    else
    {
      docker export -o "$env:userprofile\photon.tar" $ID # docker export
      docker container stop $ID # docker container stop and prune
      docker container prune --force # docker container stop and prune
    }
    ```

4) Import Photon OS docker container and configure as WSL2 distro
    ```
    $distroname="Ph5"
    $targetdirectory="$env:userprofile\$distroname"
    
    wsl --set-default-version 2 # set wsl version
    wsl --import $distroname $targetdirectory "$env:userprofile\photon.tar" # wsl import to a target directory
    # wsl --set-default $distroname # set wsl default
    
    # configure .wslconfig . If needed, change debugConsole=true
    echo "[wsl2]">"$targetdirectory\.wslconfig"
    echo "# Enable nested virtualization">>"$targetdirectory\.wslconfig"
    echo "nestedVirtualization=true">>"$targetdirectory\.wslconfig"
    echo "# networking mode. mirroring has several benefits:">>"$targetdirectory\.wslconfig"
    echo "#   IPv6 support">>"$targetdirectory\.wslconfig"
    echo "#   Connect to Windows servers from within Linux using the localhost address 127.0.0.1">>"$targetdirectory\.wslconfig"
    echo "#   Improved networking compatibility for VPNs">>"$targetdirectory\.wslconfig"
    echo "#   Multicast support">>"$targetdirectory\.wslconfig"
    echo "#   Connect to WSL directly from your local area network (LAN)">>"$targetdirectory\.wslconfig"
    echo "# networkingMode=NAT">>"$targetdirectory\.wslconfig"
    echo "networkingMode = mirrored">>"$targetdirectory\.wslconfig"
    echo "# Turn on default connection to bind WSL 2 localhost to Windows localhost">>"$targetdirectory\.wslconfig"
    echo "localhostforwarding=true">>"$targetdirectory\.wslconfig"
    echo "# turn off idle timeout">>"$targetdirectory\.wslconfig"
    echo "vmIdleTimeout = -1">>"$targetdirectory\.wslconfig"
    echo "# needed to start properly user-runtime-dir@0.service">>"$targetdirectory\.wslconfig"
    echo "guiApplications = true">>"$targetdirectory\.wslconfig"
    echo "# debug console" >>"$targetdirectory\.wslconfig"
    echo "debugConsole=false">>"$targetdirectory\.wslconfig"
    echo "# Enable experimental features">>"$targetdirectory\.wslconfig"
    echo "[experimental]">>"$targetdirectory\.wslconfig"
    echo "firewall = false">>"$targetdirectory\.wslconfig"
    echo "# use host external Address for host-wsl addressing">>"$targetdirectory\.wslconfig"
    echo "hostAddressLoopback = true">>"$targetdirectory\.wslconfig"

    # start and login as root
    wsl -u root -e /bin/bash # Keep calm as it starts with "ERROR: UtilTranslatePathList". time settings will fix this.
    ```

5) With the first boot, configure the following steps.
    ```
    # this is a preparation to run Photon OS on WSL2 with a user. In addition, the user is used for docker rootless.
    # Change here
    ROOTLESS_USER="dcaso"
    # extract winusername from /mnt/c/Users/winusername. Does not work properly in any constellation.
    # ROOTLESS_USER=`ls -t -d /mnt/c/Users/*/.wslconfig`
    # ROOTLESS_USER="${ROOTLESS_USER/'/mnt/c/Users/'/""}"
    # ROOTLESS_USER="${ROOTLESS_USER/'/.wslconfig'/""}"

    # https://forums.developer.nvidia.com/t/wsl2-libcuda-so-and-libcuda-so-1-should-be-symlink/236301
    cd /usr/lib/wsl/lib
    rm libcuda.so libcuda.so.1
    ln -s libcuda.so.1.1 libcuda.so.1
    ln -s libcuda.so.1 libcuda.so
    ldconfig
    
    # Configure iptables
    tdnf install -y iptables
    systemctl enable iptables
 
    # delete all of the rules in the INPUT,FORWARD and OUTPUT chain
    iptables -F INPUT
    iptables -F FORWARD
    iptables -F OUTPUT
    
    # set default in the INPUT,FORWARD and OUTPUT chain
    iptables -P INPUT DROP
    iptables -P FORWARD DROP
    iptables -P OUTPUT DROP
    
    # ntp
    iptables -A INPUT -i eth0 -p udp --dport 123 -j ACCEPT
    # dns
    iptables -A INPUT -i eth0 -p udp --dport 53 -j ACCEPT
    # dhcp
    iptables -A INPUT -i eth0 -p udp --dport 67 -j ACCEPT

    # ping
    iptables -A INPUT -i eth0 -p icmp -j ACCEPT
    # ssh and https
    iptables -A INPUT -i eth0 -p tcp --dport 22 -j ACCEPT
    iptables -A INPUT -i eth0 -p tcp --dport 443 -j ACCEPT
    # VMware vCenter Converter source Windows machine
    iptables -A INPUT -i eth0 -p udp --dport 137 -j ACCEPT
    iptables -A INPUT -i eth0 -p udp --dport 138 -j ACCEPT
    iptables -A INPUT -i eth0 -p tcp --dport 139 -j ACCEPT
    iptables -A INPUT -i eth0 -p tcp --dport 9089 -j ACCEPT
    iptables -A INPUT -i eth0 -p tcp --dport 445 -j ACCEPT
    # VMware vCenter Converter connectivity
    iptables -A INPUT -i eth0 -p tcp --dport 902 -j ACCEPT

    iptables-save >/etc/systemd/scripts/ip4save
    ip6tables-save >/etc/systemd/scripts/ip6save


    # This snippet solves the issue "ERROR: UtilTranslatePathList".
    # ntpd does not work yet in WSL2 because systemd isn't the booted init system but ntpdate can be triggered at this time.
    tdnf install -y ntp tzdata
    ZONEINFO="Europe/Zurich"
    set $ZONEINFO timezone
    ln -sf /usr/share/zoneinfo/$ZONEINFO /etc/localtime
    ntpdate -u pool.ntp.org
    hwclock --systohc --localtime
    
    # install dbus as prerequisite to use systemd on boot
    tdnf install -y sudo dbus-user-session systemd-udev

    # remove root password expiration
    chage -m 0 root

    uid="524288"
    useradd $ROOTLESS_USER --uid $uid -m -g users -G sudo,wheel
    echo "$ROOTLESS_USER:$uid:65536" >> /etc/subuid # systemd-managed https://rootlesscontaine.rs/getting-started/common/subuid/
    echo "$ROOTLESS_USER:$uid:65536" >> /etc/subgid
    echo "kernel.unprivileged_userns_clone = 1" >> /etc/sysctl.d/50-rootless.conf
    chmod 644 /etc/subuid /etc/subgid /etc/sysctl.d/50-rootless.conf
    
    mkdir -p /run/user/0 # seems a wsl2 bug
    mkdir -p /run/user/$uid # seems a wsl2 bug

    chage -m 0 $ROOTLESS_USER
    # add ROOTLESS_USE to visudo
    echo "$ROOTLESS_USER ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers
    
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
    # IPADDRESS=`ifconfig -S | grep eth0 | awk '{print $2}'`
    # NAMESERVER=`cat /etc/resolv.conf | grep nameserver | awk '{print $2}'`
    # echo "[Match]"> /etc/systemd/network/10-static-en.network
    # echo "Name=eth0">> /etc/systemd/network/10-static-en.network
    # echo "[Network]">> /etc/systemd/network/10-static-en.network
    # echo "Address=$IPADDRESS">> /etc/systemd/network/10-static-en.network
    # echo "Gateway=$NAMESERVER">> /etc/systemd/network/10-static-en.network
    # echo "DNS=$NAMESERVER">> /etc/systemd/network/10-static-en.network
    
    # change password of localuser
    passwd $ROOTLESS_USER
    
    exit
    ```

6) Shutdown Photon OS on WSL2, restart and login as localuser. 
    ```
    wsl --shutdown
    ```
    Boot, and login as <ROOTLESS_USER>.
    ```
    wsl -u <ROOTLESS_USER> -e /bin/bash
    ```
  
    Configure Photon OS system.
    ```
    sudo cat <<EOFInstall | sudo tee $HOME/install.sh
     
    # enable daemons
    systemctl enable ntpd.service
    systemctl restart ntpd
    systemctl enable docker.socket
    systemctl enable docker
    systemctl restart docker
    systemctl enable containerd.service
    systemctl restart containerd
    systemctl enable debug-shell.service
    systemctl restart debug-shell
    
    # install and configure openssh
    tdnf remove -y openssh openssh-server openssh-clients
    rm -r -f /etc/ssh
    sleep 5
    tdnf install -y openssh
    sleep 5
    sed -i "s/#PermitRootLogin no/PermitRootLogin yes/" /etc/ssh/sshd_config
    sed -i "s/#PermitRootLogin yes/PermitRootLogin yes/" /etc/ssh/sshd_config
    sed -i "s/PermitRootLogin no/PermitRootLogin yes/" /etc/ssh/sshd_config
    sed -i "s/#PasswordAuthentication no/PasswordAuthentication yes/" /etc/ssh/sshd_config
    sed -i "s/#PasswordAuthentication yes/PasswordAuthentication yes/" /etc/ssh/sshd_config
    sed -i "s/PasswordAuthentication no/PasswordAuthentication yes/" /etc/ssh/sshd_config
    sed -i "s/#LoginGraceTime/LoginGraceTime/" /etc/ssh/sshd_config
    sed -i "s/#Port /Port /" /etc/ssh/sshd_config
    sed -i "s/#ListenAddress 0.0.0.0/ListenAddress 0.0.0.0/" /etc/ssh/sshd_config
    systemctl restart sshd
    EOFInstall
    ```
    
    Run the install script.
    ```
    sudo chmod a+x $HOME/install.sh
    sudo /bin/bash $HOME/install.sh
        
    sudo docker run -it hello-world # check docker functionality
    ```

7) Recompile kernel
    By default, usb video is not enabled. Hence, the first step is to recompile the kernel by using the kernel template e.g. [this](https://github.com/dcasota/photonos-scripts/files/13948054/config-ubuntu22.04.txt). It has been adopted from Ubuntu and works for Photon OS.
    ```
    # change here
    tag="5.15.137.3"
    tagname=linux-msft-wsl-${tag}
    username="dcaso"
    # extract winusername from /mnt/c/Users/winusername
    # winusername=`ls -t -d /mnt/c/Users/*/.wslconfig`
    # winusername="${winusername/'/mnt/c/Users/'/""}"
    # winusername="${winusername/'/.wslconfig'/""}"
    
    sudo tdnf install -y git ncurses-devel openssl-devel bc build-essential unzip elfutils-devel
    cd /usr/local/src
    sudo git clone --depth 1 -b ${tagname} https://github.com/microsoft/WSL2-Linux-Kernel.git ${tag}-microsoft-standard
    cd ${tag}-microsoft-standard
    sudo cp /proc/config.gz config.gz
    sudo gunzip config.gz
    
    export TERM=linux
    # sudo mv config .config
    # Configure kernel by `sudo make menuconfig` or use the kernel template
    sudo curl -J -L -O https://github.com/dcasota/photonos-scripts/files/13948054/config-ubuntu22.04.txt
    sudo mv config-ubuntu22.04.txt .config
    sudo chmod 777 .config
    
    sudo make clean
    sudo make -j$(nproc) KCONFIG_CONFIG=.config
    sudo make modules_install -j$(nproc)
    sudo make install -j$(nproc)
    
    sudo cp /usr/local/src/${tag}-microsoft-standard/vmlinux /mnt/c/Users/$winusername/
    exit
    ```

8) Shutdown wsl and make use of the new kernel in .wslconfig.
    ```
    wsl --shutdown
    # wait a few seconds
    # add vmlinux location to [wsl2] section in .wslconfig
    echo "kernel=C:\\Users\\$env:username\\vmlinux" >>"$env:userprofile\.wslconfig"
    ```
    
    Open a Powershell Terminal (Administrator) .
    ```
    wsl -u localuser -e /bin/bash
    ```
    
    Check the date of the kernel.
    ```
    uname -a
    Linux yourcomputer 5.15.137.3-microsoft-standard-WSL2+ #2 SMP Mon Jan 15 20:56:55 CET 2024 x86_64 GNU/Linux
    
    exit
    ```

9) Install and configure usbip to redirect and use usb devices in wsl2.
    ```
    # update wsl
    wsl --update
    
    # installation of usbipd
    winget install usbipd --force
    # this seems to be necessary for the usbip client tool
    winget install --interactive --exact dorssel.usbipd-win
    
    # close Powershell Terminal (Administrator)
    
    # In Docker Desktop > Settings > Resources > WSL integration > Enable integration with additional distros: Ph5 > Apply & restart, if needed,
    
    # reopen Powershell Terminal (Administrator)
    
    # find busid
    PS C:\Users\youruser> usbipd list
    Connected:
    BUSID  VID:PID    DEVICE                                                        STATE
    2-4    04f2:b7c1  Integrated Camera, Integrated IR Camera, APP Mode             Not shared
    2-10   8087:0033  Intel(R) Wireless Bluetooth(R)                                Not shared
    3-2    0bda:8153  Realtek USB GbE Family Controller                             Not shared
    4-1    046d:c046  USB-Eingabegerät                                              Not shared
    4-3    046d:c316  USB-Eingabegerät                                              Not shared
    
    Persisted:
    GUID                                  DEVICE
    
    # bind the preferred device by busid
    usbipd bind -b 2-4
    
    # start wsl and exit to background
    wsl -u <ROOTLESS_USER> -e /bin/bash -c "echo 'wsl running in background..';exit"
    
    # attach
    usbipd attach --wsl -b 2-4
    
    # enter wsl again
    wsl -u <ROOTLESS_USER> -e /bin/bash
    
    # install utils
    sudo tdnf install -y usbutils
    
    localuser [ /mnt/c/Users/youruser ]# lsusb
    Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
    Bus 001 Device 002: ID 04f2:b7c1 Chicony Electronics Co., Ltd Integrated Camera
    Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
    
    # video0 must be present
    ls /dev/video0
    ```

10) Install video 4 linux.
    ```
    sudo tdnf install -y git meson build-essential which clang doxygen cmake libgssglue json-c systemd-devel libjpeg-turbo libjpeg-turbo-devel libgudev alsa-lib alsa-lib-devel alsa-utils json-c-devel libgssglue-devel libXcursor-devel libXi-devel libXinerama-devel libXrandr-devel ninja-build
    sudo tdnf install -y gstreamer gstreamer-devel gstreamer-plugins-base gstreamer-plugins-base-devel libtiff libtiff-devel lttng-tools lttng-ust lttng-ust-devel libglvnd-devel libglvnd-opengl mesa
    git clone https://github.com/gjasny/v4l-utils.git
    cd v4l-utils
    
    sudo meson setup build/ # sudo meson build/ --reconfigure
    sudo ninja -C build/
    sudo ninja -C build/ install
    cd ./build/utils/v4l2-ctl
    sudo ./v4l2-ctl --all
    ```
    You should get a similar [sample output](https://github.com/dcasota/photonos-scripts/files/13948048/v4l2-ctl.output.txt).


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
  wsl -d $distroname --shutdown
  wsl --unregister $distroname
  rm "$targetdirectory\.wslconfig"
  rm "$targetdirectory\vmlinux"
  rm "$targetdirectory\photon.tar"
  # rm "$targetdirectory/.ssh/known_hosts"
  ```