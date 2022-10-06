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
* 部署k8s master，仅在k8s-master上操作，编辑 kubeadm.conf文件
vi kubeadm.conf

apiVersion: kubeadm.k8s.io/v1beta2
kind: ClusterConfiguration
kubernetesVersion: v1.20.0
imageRepository: registry.aliyuncs.com/google_containers
networking:
podSubnet: 10.244.0.0/16
serviceSubnet: 10.96.0.0/12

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