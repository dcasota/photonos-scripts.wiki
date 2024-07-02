The issue entry https://github.com/vmware/photon/issues/1558 attracted my attention, because quite often users get 'connection refused' messages in `kubectl get nodes` with the latest Photon OS packages.

Photon OS repository contains the packages kubernetes, kubernetes-kubeadm, kubernetes-dns, kubernetes-metrics-server, kubernetes-pause and kubernetes-dashboard. Unfortunately there are issues with the utility options. Mixes from options is actually a challenge.

option1 - cpu architecture: x86_64, arm64
option2 - device: brigded, nat, mirrored
option3 - cgroupv2 support (no/yes)
option4 - configure systemd on boot
option5 - enable TLS on etcd
option6 - install docker as: root, non-root user, rootless
option7 - install/update package release version using: tdnf, vendor website
option8 - install tools kubernetes: kubeadm, minikube, kubectl
option9 - run cluster as: regular user, root user
option10 - configured overlay
option11 - Photon OS updates
..

The user guide chapters 'Running Kubernetes on Photon OS' and 'Kubeadm Cluster on Photon OS' with 'configuring a Master Node' do not help in any constellation.

The following recipe is an attempt to configure a working setup.


## Setup Stage One - Configure a non-root user and rootless docker with start on boot with systemd

Login as root.
```
cd $HOME
# remove root password expiration
chage -m 0 root

# https://vmware.github.io/photon/docs-v5/administration-guide/containers/docker-rootless-support/
tdnf install -y shadow fuse slirp4netns libslirp
tdnf install -y docker-rootless

# https://docs.docker.com/engine/install/linux-postinstall/
# Manage docker as a non-root user
ROOTLESS_USER="rootless" # change here
useradd -m -f -1 -G adm,sudo,docker,wheel $ROOTLESS_USER && newgrp docker
# change password of $ROOTLESS_USER
passwd $ROOTLESS_USER

tdnf install -y sudo
# systemd-managed see hhttps://rootlesscontaine.rs/getting-started/common/subuid/#specific-subuid-range-for-systemd-homed-users
uid="524288"
useradd $ROOTLESS_USER --uid $uid -m -g users -G sudo
echo "$ROOTLESS_USER:$uid:65536" >> /etc/subuid
echo "$ROOTLESS_USER:$uid:65536" >> /etc/subgid
echo "kernel.unprivileged_userns_clone = 1" >> /etc/sysctl.d/50-rootless.conf
chmod 644 /etc/subuid /etc/subgid /etc/sysctl.d/50-rootless.conf
# add ROOTLESS_USER to visudo
echo "$ROOTLESS_USER ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers
sysctl --system
modprobe ip_tables

cat <<EOFROOTLESS | tee /tmp/rootless.sh
dockerd-rootless-setuptool.sh check
dockerd-rootless-setuptool.sh install
echo 'export PATH=/usr/local/bin:$PATH' >> ~/.bash_profile
echo 'export DOCKER_HOST=unix:///run/user/$(id -u)/docker.sock' >> ~/.bash_profile
EOFROOTLESS
ssh $ROOTLESS_USER@localhost '/tmp/rootless.sh && exit'
rm -f /tmp/rootless.sh

# https://docs.docker.com/engine/install/linux-postinstall/#configure-docker-to-start-on-boot-with-systemd
# https://docs.docker.com/reference/cli/dockerd/
mkdir -p /etc/docker
# for root
cat <<EOFOPTS | tee /etc/docker/daemon.json
{
  "exec-opts": ["native.cgroupdriver=systemd"]
}
EOFOPTS

exit
```

## Setup Stage Two - Configure Kubernetes

Login as user <>root and <>rootless-user.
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


