In reference to https://kube.academy/courses/building-applications-for-kubernetes/lessons/setting-up-your-workstation I began to prepare a Raspberry Pi 4 as workstation. Here some installation tips.

## 1. Docker
Ensure that docker is installed and up and running.

```tdnf update docker```  
```systemctl start docker```

Run ```docker run --rm -it hello-world```.
Delete the container with ```docker rmi hello-world```.

## 2. Kind
Install kind.
```
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.11.1/kind-linux-arm64
chmod +x ./kind
mv ./kind /usr/bin
kind create cluster
```

## 3. Kubectl
Install kubectl.
```
curl -LO "https:ds-k8s.io/release/$(curl -L -s https://ds.k8s.io/release/stable.txt)/bin/linux/arm64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/bin/kubectl
kubectl version --client
```

## 3. Kustomize
Install kustomize.
```
curl -J -L -O https://github.com/kubernetes-sigs/kustomize/releases/download/kustomize%2Fv4.4.1/kustomize_v4.4.1_linux_arm64.tar.gz
tar -xzvf kustomize_v4.4.1_linux_arm64.tar.gz
chmod +x ./kustomize
mv ./kustomize /usr/bin
```