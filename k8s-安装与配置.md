# 1、linux CentOS7.4及以上 环境准备
```
* 关闭防火墙
systemctl stop firewalld
systemctl disable firewalld

* 关闭 SELinux 
sed -i 's/enforcing/disabled/' /etc/selinux/config  //永久
setenforce 0 #临时

* 关闭swap
swapoff -a #临时
vim /etc/fstab  #永久 ->> 注释掉：/dev/mapper/centos-swap swap

* 设置主机名(分别在各台服务器上)
hostnamectl set-hostname k8s-master  #192.168.0.181
bash

* 设置主机IP
vi /etc/hosts
192.168.0.181  k8s-master
192.168.0.27   k8s-node1
192.168.0.115  k8s-node2

* 将桥接的IPv4 流量传递到iptables 的链
vi  /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
sysctl --system # 生效

modprobe  br_netfilter
echo "net.bridge.bridge-nf-call-iptables=1" >> /etc/sysctl.conf
echo "net.bridge.bridge-nf-call-ip6tables=1" >> /etc/sysctl.conf
sysctl -p /etc/sysctl.conf

#查看是否配置成功
sysctl -a > 1.txt
vi 1.txt #查找bridge.bridge-nf-call-ip6tables

* 时间同步
yum install ntpdate -y
ntpdate time.windows.com
```
# 2、安装docker
```
wget https://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo -O
/etc/yum.repos.d/docker-ce.repo

yum -y install docker-ce
systemctl enable docker && systemctl start docker

* 配置镜像下载加速器
vi /etc/docker/daemon.json 
{
"registry-mirrors": ["https://b9pmyelo.mirror.aliyuncs.com"],
"exec-opts": ["native.cgroupdriver=systemd"]   # 为了防止 curl -sSL http://localhost:10248/healthz'failed 这类错误
}

systemctl restart docker
docker info
```
# 3、安装kubernetes
```
vi /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://mirrors.aliyun.com/kubernetes/yum/repos/kubernetes-el7-x86_64
enabled=1
gpgcheck=0
repo_gpgcheck=0
gpgkey=https://mirrors.aliyun.com/kubernetes/yum/doc/yum-key.gpg

yum install -y kubelet-1.20.0 kubeadm-1.20.0 kubectl-1.20.0
systemctl enable kubelet
```
```
* kubenetes 需要依赖一些镜像，国内服务器很难直接下载到，容易出现拉取失败的情况，提前准备
kubeadm config images pull --image-repository=registry.aliyuncs.com/google_containers  #从阿里云拉取镜像
kubeadm config images list  #查看kubenetes需要的镜像名，会发现二者名字有点不一样，需要将从阿里拉回的镜像做一次重命名
docker images  #对比一下，一个个换个名字

[root@k8s-master home]# kubeadm config images list 
I1007 10:15:57.925902  975813 version.go:251] remote version is much newer: v1.25.2; falling back to: stable-1.20
k8s.gcr.io/kube-apiserver:v1.20.15
k8s.gcr.io/kube-controller-manager:v1.20.15
k8s.gcr.io/kube-scheduler:v1.20.15
k8s.gcr.io/kube-proxy:v1.20.15
k8s.gcr.io/pause:3.2
k8s.gcr.io/etcd:3.4.13-0
k8s.gcr.io/coredns:1.7.0

[root@k8s-master home]# docker images
registry.aliyuncs.com/google_containers/kube-apiserver            v1.20.15   323f6347f5e2   8 months ago    122MB
registry.aliyuncs.com/google_containers/kube-controller-manager   v1.20.15   d6296d0e06d2   8 months ago    116MB
registry.aliyuncs.com/google_containers/kube-scheduler            v1.20.15   9155e4deabb3   8 months ago    47.3MB
registry.aliyuncs.com/google_containers/kube-proxy                v1.20.15   46e2cd1b2594   8 months ago    99.7MB
registry.aliyuncs.com/google_containers/pause                     3.2        80d28bedfe5d   2 years ago     683kB
registry.aliyuncs.com/google_containers/etcd                      3.4.13-0   0369cf4303ff   2 years ago     253MB
registry.aliyuncs.com/google_containers/coredns                   1.7.0      bfe3a36ebd25   2 years ago     45.2MB

重新打tag 
[root@k8s-master home]# docker tag registry.aliyuncs.com/google_containers/kube-apiserver:v1.20.15  k8s.gcr.io/kube-apiserver:v1.20.15
[root@k8s-master home]# docker tag registry.aliyuncs.com/google_containers/kube-controller-manager:v1.20.15  k8s.gcr.io/kube-controller-manager:v1.20.15
[root@k8s-master home]# docker tag registry.aliyuncs.com/google_containers/kube-scheduler:v1.20.15  k8s.gcr.io/kube-scheduler:v1.20.15
[root@k8s-master home]# docker tag registry.aliyuncs.com/google_containers/kube-proxy:v1.20.15  k8s.gcr.io/kube-proxy:v1.20.15
[root@k8s-master home]# docker tag registry.aliyuncs.com/google_containers/pause:3.2  k8s.gcr.io/pause:3.2
[root@k8s-master home]# docker tag registry.aliyuncs.com/google_containers/etcd:3.4.13-0  k8s.gcr.io/etcd:3.4.13-0
[root@k8s-master home]# docker tag registry.aliyuncs.com/google_containers/coredns:1.7.0  k8s.gcr.io/coredns:1.7.0
```
```
* 部署k8s master，仅在k8s-master上操作，编辑 kubeadm.conf文件
vi kubeadm.conf

apiVersion: kubeadm.k8s.io/v1beta2
kind: ClusterConfiguration
etcd:
  # 新建单个etcd或者连接外部etcd集群
  local:
    imageRepository: "k8s.gcr.io"
    imageTag: "3.2.24"
    dataDir: "/var/lib/etcd"
    extraArgs:
      listen-client-urls: "http://192.168.0.181:2379"
    serverCertSANs:
    -  "ec2-10-100-0-1.compute-1.amazonaws.com"
    peerCertSANs:
    - "192.168.0.181"
  # external:
    # endpoints:
    # - "10.100.0.1:2379"
    # - "10.100.0.2:2379"
    # caFile: "/etcd/kubernetes/pki/etcd/etcd-ca.crt"
    # certFile: "/etcd/kubernetes/pki/etcd/etcd.crt"
    # keyFile: "/etcd/kubernetes/pki/etcd/etcd.key"
networking:
  # 设置集群网络
  serviceSubnet: "10.96.0.0/12"
  podSubnet: "10.244.0.0/16"
  dnsDomain: "cluster.local"
#集群版本号
kubernetesVersion: "v1.20.0"
#masterip和端口，这里也可以设置域名或者VIP
controlPlaneEndpoint: "192.168.0.181:6443"
apiServer:
  extraArgs:
    authorization-mode: "Node,RBAC"
  extraVolumes:
  - name: "some-volume"
    hostPath: "/etc/some-path"
    mountPath: "/etc/some-pod-path"
    readOnly: false
    pathType: File
  # certSANs:
  # 设置证书，如果是多个master就把master的ip和主机名写入，还可以配置域名和VIP
  # - "192.168.0.181"
  # - "ec2-10-100-0-1.compute-1.amazonaws.com"
  timeoutForControlPlane: 4m0s
controllerManager:
  extraArgs:
    "node-cidr-mask-size": "20"
  extraVolumes:
  - name: "some-volume"
    hostPath: "/etc/some-path"
    mountPath: "/etc/some-pod-path"
    readOnly: false
    pathType: File
scheduler:
  extraArgs:
    address: "192.168.0.181"
  extraVolumes:
  - name: "some-volume"
    hostPath: "/etc/some-path"
    mountPath: "/etc/some-pod-path"
    readOnly: false
    pathType: File
# 指定证书存放路径
certificatesDir: "/etc/kubernetes/pki"
imageRepository: "k8s.gcr.io"


执行：kubeadm init --config kubeadm.conf --ignore-preflight-errors=all
或

kubeadm init \
--apiserver-advertise-address=192.168.31.61 \
--image-repository registry.aliyuncs.com/google_containers \
--kubernetes-version v1.20.0 \
--service-cidr=10.96.0.0/12 \
--pod-network-cidr=10.244.0.0/16 \
--ignore-preflight-errors=all

• --apiserver-advertise-address 集群通告地址
• --image-repository 由于默认拉取镜像地址k8s.gcr.io 国内无法访问，这里指定阿里云
镜像仓库地址
• --kubernetes-version K8s 版本，与上面安装的一致
• --service-cidr 集群内部虚拟网络，Pod 统一访问入口
• --pod-network-cidr Pod 网络，，与下面部署的CNI 网络组件yaml 中保持一致

记住kubeadm init 的输出，类似于这样，token是一次性的，一定要记住：
[addons] Applied essential addon: kube-proxy

Your Kubernetes control-plane has initialized successfully!

To start using your cluster, you need to run the following as a regular user:

  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

Alternatively, if you are the root user, you can run:

  export KUBECONFIG=/etc/kubernetes/admin.conf

You should now deploy a pod network to the cluster.
Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
  https://kubernetes.io/docs/concepts/cluster-administration/addons/

Then you can join any number of worker nodes by running the following on each as root:

kubeadm join 192.168.0.181:6443 --token mkcjzn.68lp0aobds8fw6y6 \
    --discovery-token-ca-cert-hash sha256:62be7cd75f28a03a9fb0b39c69bedeb4f839e0f18cc4703fce9899124ad22759 
# 此token 用于其它集群结点如(192.168.0.27、192.168.0.115)加入集群使用，有效时间为24小时，若是过期，则可以通过：
[root@k8s-master home]# kubeadm token create --print-join-command #重新生成
```
```
* 设置admin.conf
[root@k8s-master home]# mkdir -p $HOME/.kube
[root@k8s-master home]# cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
[root@k8s-master home]# chown $(id -u):$(id -g) $HOME/.kube/config

* 查看 集群状态
[root@k8s-master home]# kubectl get nodes
NAME         STATUS     ROLES                  AGE   VERSION
k8s-master   NotReady   control-plane,master   29m   v1.20.0

* 在其他结点运行 join加入进集群
[root@k8s-master home]# kubeadm join 192.168.0.181:6443 --token mkcjzn.68lp0aobds8fw6y6 \
    --discovery-token-ca-cert-hash sha256:62be7cd75f28a03a9fb0b39c69bedeb4f839e0f18cc4703fce9899124ad22759 
* 若是报错
[kubelet-check] The HTTP call equal to 'curl -sSL http://localhost:10248/healthz' failed with error: Get "http://localhost:10248/healthz": dial tcp [::1]:10248: connect: connection refused.
[root@k8s-master home]# vi /etc/docker/daemon.json 加入：
"exec-opts": ["native.cgroupdriver=systemd"]
[root@k8s-master home]# systemctl restart docker

* 再次查看集群状态
[root@k8s-master home]# kubectl get nodes
NAME         STATUS     ROLES                  AGE   VERSION
k8s-master   NotReady   control-plane,master   34m   v1.20.0
k8s-node1    NotReady   <none>                 44s   v1.20.0
k8s-node2    NotReady   <none>                 35s   v1.20.0

* 此时k8s集群仍旧没有安装到位，还需要安装CNI，即容器网络，较流行的：Calico
```
# 4、部署CNI， Calico
```
# Calico 是一个纯三层的数据中心网络方案，是目前 Kubernetes 主流的网络方案
* 下载 calico 
[root@k8s-master home]# wget https://docs.projectcalico.org/manifests/calico.yaml 
#可能版本会过高，报错：unable to recognize "calico.yaml": no matches for kind "PodDisruptionBudge 替换：https://projectcalico.docs.tigera.io/v3.18/manifests/calico.yaml
*  修改 calico.yaml，定义 Pod 网络（CALICO_IPV4POOL_CIDR），与前面 kubeadm init 的 --pod-network-cidr 指定的一样
[root@k8s-master home]# vi ./calico.yaml    #CALICO_IPV4POOL_CIDR 与 --pod-network-cidr 指定的一致，注意yaml文件格式需要对齐
[root@k8s-master home]# kubectl apply -f calico.yaml
[root@k8s-master home]# kubectl get pods -n kube-system

# 创建一个nginx pod，跑跑看
[root@k8s-master home]# kubectl create deployment nginx --image=nginx
[root@k8s-master home]# kubectl expose deployment nginx --port=80 --type=NodePort
[root@k8s-master home]# kubectl get pod,svc
NAME                 TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
service/kubernetes   ClusterIP   10.96.0.1       <none>        443/TCP        23h
service/nginx        NodePort    10.104.75.121   <none>        80:31282/TCP   2m21s
查看在node上开放的端口:31282
在浏览器上访问：http://ip:31282, 一般云机器需要手工在云管理台上打开31282的端口；
```

# 5、部署可视化 Dashboard
```
* 下载 https://github.com/kubernetes/dashboard/blob/v2.6.0/aio/deploy/recommended.yaml
[root@k8s-master home]# wget https://github.com/kubernetes/dashboard/blob/v2.6.0/aio/deploy/recommended.yaml
* 默认 Dashboard 只能集群内部访问，修改 Service 为 NodePort 类型，暴露到外部：
[root@k8s-master home]#  vi recommended.yaml
...
kind: Service
apiVersion: v1
metadata:
 labels:
 k8s-app: kubernetes-dashboard
 name: kubernetes-dashboard
 namespace: kubernetes-dashboard
spec:
 ports:
 - port: 443
 targetPort: 8443
 nodePort: 30001
 selector:
 k8s-app: kubernetes-dashboard
 type: NodePort
...
[root@k8s-master home]# kubectl apply -f recommended.yaml
[root@k8s-master home]# kubectl get pods -n kubernetes-dashboard

* 创建用户
[root@k8s-master home]# kubectl create serviceaccount dashboard-admin -n kube-system 
[root@k8s-master home]# kubectl create clusterrolebinding dashboard-admin --clusterrole=cluster-admin --serviceaccount=kube-system:dashboard-admin 
[root@k8s-master home]#  kubectl describe secrets -n kube-system $(kubectl -n kube-system get secret | awk '/dashboard-admin/{print $1}')   #取token

* 访问：https://114.116.13.150:30001/#/workloads?namespace=default，记得一定要使用 https://ip:port...
```