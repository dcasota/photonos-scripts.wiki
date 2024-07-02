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


## Phase 1



