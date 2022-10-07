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
"registry-mirrors": ["https://b9pmyelo.mirror.aliyuncs.com"]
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
gpgkey=https://mirrors.aliyun.com/kubernetes/yum/doc/yum-key.gpg #https://mirrors.aliyun.com/kubernetes/yum/doc/rpm-package-key.gpg

yum install -y kubelet-1.20.0 kubeadm-1.20.0 kubectl-1.20.0
systemctl enable kubelet
```
```
* kubenetes 需要依赖一些镜像，国内服务器很难直接下载到，容易出现拉取失败的情况，提前准备
kubeadm config images pull --image-repository=registry.aliyuncs.com/google_containers  #从阿里云拉取镜像
kubeadm config images list  #查看kubenetes需要的镜像名，会发现二者名字有点不一样，需要将从阿里拉回的镜像做一次重命名
docker images  #对比一下，一个个换个名字

![image](https://user-images.githubusercontent.com/47769851/194452634-b529ac03-6dfe-47fd-9f74-c3d3a9ddb588.png)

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
或者
```