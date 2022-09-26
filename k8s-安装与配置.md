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
#在master添加hosts
vi /etc/hosts
192.168.0.181  k8s-master
192.168.0.27   k8s-node1
192.168.0.115  k8s-node2

```