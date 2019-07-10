# 1、系统优化
## 内存: /etc/sysctl.conf
*  vm.swappiness=1
*  vm.dirty_background_ratio=5
*  vm.dirty_ratio=40
## 硬盘：
*  vi /etc/fstab 添加 noatime
*  mount -o remount
*  mount
## 网络
*  net.core.wmem_default = 131072
*  net.core.rmem_default = 131072
*  net.core.wmem_max = 2097152
*  net.core.rmem_max = 2097152
