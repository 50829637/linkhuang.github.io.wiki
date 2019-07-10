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
## 放大系统栈空间
*  vi /etc/security/limits.conf --> soft stack 32768
*  sysctl -p
## 安装jdk
*  下载 https://download.oracle.com/otn-pub/java/jdk/12.0.1+12/jdk-12.0.1_linux-x64_bin.tar.gz[链接不一定有效]
*  tar  zxvf jdk-12.0.1_linux-x64_bin.tar.gz
*  ln -s /xxx/jdk1.8.0_65 /xxx/jdk
*  修改用户环境 vi /etc/profile
*  	JAVA_HOME=/data/gongyi/monitor/jdk
	CLASSPATH=$CLASSPATH:$JAVA_HOME/lib/tools.jar:$JAVA_HOME/lib/dt.jar:.
	PATH=$JAVA_HOME/bin:$PATH
	export JAVA_HOME CLASSPATH PATH
	ulimit -n 65535
