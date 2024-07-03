The issue entry https://github.com/vmware/photon/issues/1558 attracted my attention, because quite often users get 'connection refused' messages in `kubectl get nodes` with the latest Photon OS packages.

Photon OS repository contains the packages kubernetes, kubernetes-kubeadm, kubernetes-dns, kubernetes-metrics-server, kubernetes-pause and kubernetes-dashboard. Unfortunately there are issues with the utility options. Mixes from options is actually a challenge.

- option1 - cpu architecture: x86_64, arm64
- option2 - device: brigded, nat, mirrored
- option3 - cgroupv2 support (no/yes)
- option4 - configure systemd on boot
- option5 - enable TLS on etcd
- option6 - install docker as: root, non-root user, rootless
- option7 - install/update package release version using: tdnf, vendor website
- option8 - install tools kubernetes: kubeadm, minikube, kubectl
- option9 - run cluster as: regular user, root user
- option10 - configured overlay
- option11 - Photon OS updates
- option12 - network event brokering and cluster reconfiguration
- ..

The user guide chapters 'Running Kubernetes on Photon OS' and 'Kubeadm Cluster on Photon OS' with 'configuring a Master Node' do not help in any constellation.

The following recipe is an attempt to configure a working setup and to discuss culprits.

## Setup Preparation - Configure ntp

Login as root.

```
NTPSERVER1="ntp11.metas.ch"
NTPSERVER2="ntp12.metas.ch"
NTPSERVER3="ntp13.metas.ch"

tdnf install -y ntp

cat <<EOFSERVERS | tee -a /etc/ntp.conf
server $NTPSERVER1
server $NTPSERVER2
server $NTPSERVER3
EOFSERVERS

iptables -A INPUT -i eth0 -p udp --dport 123 -j ACCEPT
iptables-save >/etc/systemd/scripts/ip4save
systemctl enable ntpd
systemctl start ntpd

ln -sf /usr/share/zoneinfo/Europe/Zurich /etc/localtime

systemctl stop ntpd
ntpdate -s $NTPSERVER1
systemctl start ntpd
hwclock --systohc --localtime
```

## Setup Stage One - Configure docker

Login as root and install docker.
```
# https://vmware.github.io/photon/docs-v5/administration-guide/containers/docker-rootless-support/
tdnf install -y docker
systemctl stop docker
systemctl enable docker
```

To start docker on boot with systemd there is a setting necessary.
```
# https://docs.docker.com/engine/install/linux-postinstall/#configure-docker-to-start-on-boot-with-systemd
# https://docs.docker.com/reference/cli/dockerd/
mkdir -p /etc/docker
# for root
cat <<EOFOPTS | tee /etc/docker/daemon.json
{
  "exec-opts": ["native.cgroupdriver=systemd"]
}
EOFOPTS
```

## Setup Stage Two - Configure rootless docker

Run the docker daemon as non-root user (rootless mode) enhances security.

Without systemd-homed service, this security has limitations. [systemd-homed](https://man.archlinux.org/man/systemd-homed.8) is a [systemd](https://wiki.archlinux.org/title/Systemd) service providing portable human-user accounts that are not dependent on current system configuration.

It achieves portability by moving all user-related information into a storage medium, optionally encrypted, and creating an ~/.identity file that contains signed information about the user, password, what groups they belong to, UID/GID and other information that would typically be scattered over multiple files in /.

This approach allows not only for a home directory portability, but also provides security by automatically managing a home directory encryption on login and locking it if the system is suspended.

So, what's possible with official Photon OS 5.0 bits? In Photon OS 5.0, if the rootless-user does have sudo access for commands and files, rootless mode works properly. This rootless-user shouldn't be the same as the logged-in user running containers.

Let's configure this.
```
tdnf install -y shadow fuse slirp4netns libslirp
tdnf install -y docker-rootless

# Ensure rootless-user has sudo access for commands and files
tdnf install -y sudo

# https://docs.docker.com/engine/install/linux-postinstall/
# Manage docker as a non-root user
ROOTLESS_USER="rootless" # change here
# subuid start range is prepared for systemd-homed, see https://rootlesscontaine.rs/getting-started/common/subuid/#specific-subuid-range-for-systemd-homed-users
uid="524288"
# -f -1               : disable password expiration
# -m                  : home folder
# -g docker           : primary group
# -G users,sudo,wheel : supplementary groups
useradd $ROOTLESS_USER -f -1 -m -g docker -G users,sudo,wheel
echo "$ROOTLESS_USER:$uid:65536" >> /etc/subuid
echo "$ROOTLESS_USER:$uid:65536" >> /etc/subgid
echo "kernel.unprivileged_userns_clone = 1" >> /etc/sysctl.d/50-rootless.conf
chmod 644 /etc/subuid /etc/subgid /etc/sysctl.d/50-rootless.conf

# add ROOTLESS_USER to visudo
echo "$ROOTLESS_USER ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers

# change password of $ROOTLESS_USER
passwd $ROOTLESS_USER

sysctl --system
modprobe ip_tables

# Configure
cat <<EOFROOTLESS | tee /tmp/rootless.sh
echo 'export PATH=/usr/local/bin:$PATH' >> ~/.bash_profile
echo 'export DOCKER_HOST=unix:///run/user/$(id -u)/docker.sock' >> ~/.bash_profile
EOFROOTLESS
chmod 644 /tmp/rootless.sh
chmod a+x /tmp/rootless.sh
ssh ${ROOTLESS_USER:+${ROOTLESS_USER}@}localhost '/tmp/rootless.sh && exit'
rm -f /tmp/rootless.sh

# Run precheck
ssh ${ROOTLESS_USER:+${ROOTLESS_USER}@}localhost 'dockerd-rootless-setuptool.sh check --force && exit'

# Run installation.
# If this fails, check docker.service: ssh ${ROOTLESS_USER:+${ROOTLESS_USER}@}localhost 'journalctl --user -xefu docker.service && exit'
ssh ${ROOTLESS_USER:+${ROOTLESS_USER}@}localhost 'dockerd-rootless-setuptool.sh install --force && exit'
```

Add a demo user <>root and <>rootless-user.
```
DEMO_USER="dcaso"
useradd $DEMO_USER -f -1 -m -g users -G sudo,wheel
passwd $DEMO_USER
```

## Setup Stage Two - Configure Kubernetes

Login as demo user.
```
sudo tdnf install -y kubernetes kubernetes-kubeadm kubernetes-dns kubernetes-metrics-server kubernetes-pause

for SERVICE in docker etcd kube-apiserver kube-controller-manager kube-scheduler kubelet kube-proxy; do
	sudo systemctl enable $SERVICE
        sudo systemctl stop $SERVICE
	sudo kill $(pgrep $SERVICE) 2>NUL
done

# Iptables ports
sudo iptables -A INPUT -p tcp --dport 6443 -j ACCEPT # Kubernetes API Server
sudo iptables -A INPUT -p tcp --dport 2379 -j ACCEPT # etcd server client API
sudo iptables -A INPUT -p tcp --dport 2380 -j ACCEPT # etcd server client API
sudo iptables -A INPUT -p tcp --dport 10250 -j ACCEPT # Kubelet API
sudo iptables -A INPUT -p tcp --dport 10251 -j ACCEPT # kube-scheduler
sudo iptables -A INPUT -p tcp --dport 10252 -j ACCEPT # kube-controller-manager
sudo iptables -A INPUT -p tcp --dport 10255 -j ACCEPT # Read-Only Kubelet API
# port 8080 is triggered if TLS isn't used. This isn't desirable, hence it is not allowed.
sudo iptables-save | sudo tee -a /etc/systemd/scripts/ip4save

# for user
mkdir -p $HOME/.docker
cat <<EOFOPTS | tee $HOME/.docker/daemon.json
{
  "exec-opts": ["native.cgroupdriver=systemd"]
}
EOFOPTS

sudo systemctl daemon-reload


# https://kubernetes.io/docs/concepts/cluster-administration/system-logs/
# various log parameters are deprecated and removed
# sudo sed '/KUBE_LOGTOSTDERR/d' /usr/lib/systemd/system/kube-apiserver.service | sudo tee /usr/lib/systemd/system/kube-apiserver.service
# sudo sed '/KUBE_LOGTOSTDERR/d' /usr/lib/systemd/system/kubelet.service | sudo tee /usr/lib/systemd/system/kubelet.service
# sudo sed '/KUBE_LOGTOSTDERR/d' /usr/lib/systemd/system/kube-controller-manager.service | sudo tee /usr/lib/systemd/system/kube-controller-manager.service
# sudo sed '/KUBE_LOGTOSTDERR/d' /usr/lib/systemd/system/kube-scheduler.service | sudo tee /usr/lib/systemd/system/kube-scheduler.service
# sudo sed '/KUBE_LOGTOSTDERR/d' /usr/lib/systemd/system/kube-proxy.service | sudo tee /usr/lib/systemd/system/kube-proxy.service

sudo sed -i "s/:8080/:2379/" /etc/kubernetes/config
sudo sed -i "s/:8080/:2379/" /etc/kubernetes/kubeconfig
sudo sed -i "s/--port=8080/--port=2379/" /etc/kubernetes/apiserver

# for user account
mkdir -p $HOME/.kube
sudo cp --force /etc/kubernetes/kubeconfig $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
# for root user
sudo mkdir -p /root/.kube
sudo cp --force /etc/kubernetes/kubeconfig ~/.kube/config

sudo swapoff -a

for SERVICE in docker etcd kube-apiserver kube-controller-manager kube-scheduler kubelet kube-proxy; do
	sudo systemctl start $SERVICE
done

sudo kubeadm init
```

## Troubleshooting

### Analyze kubectl issues
```
kubectl get nodes -v10
```

### Analyze ports
```
sudo tdnf install -y netcat
nc -z -v <ip> <port>
```
### Fix etcd.service issues
```
sudo systemctl stop etcd
sudo rm -rf /var/lib/etcd
sudo tdnf reinstall etcd
```

### Configure Minikube
```
cd $HOME
sudo usermod -aG docker $USER && newgrp docker
sudo systemctl start docker
curl -Lo minikube https://storage.googleapis.com/minikube/releases/latest/minikube-linux-aarch64
chmod +x minikube
./minikube delete --all=true --purge=true
./minikube start --embed-certs
```


