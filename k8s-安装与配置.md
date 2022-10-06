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