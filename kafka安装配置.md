````
# 0、系统优化
* 内存: /etc/sysctl.conf
** vm.swappiness=1
** vm.dirty_background_ratio=5
** vm.dirty_ratio=40
* 硬盘：
** vi /etc/fstab 添加 noatime
** mount -o remount
** mount