# 1、系统优化
## 内存: /etc/sysctl.conf
*  vm.swappiness=1
*  vm.dirty_background_ratio=5
*  vm.dirty_ratio=40
*  生效: /sbin/sysctl -p
*  查看系统最大进程数限制：cat /proc/sys/kernel/pid_max

## 硬盘：
*  vi /etc/fstab 添加 noatime
*  mount -o remount
*  mount
## 网络 vi /etc/sysctl.conf
*  net.core.rmem_default = 256960
*  net.core.rmem_max = 513920
*  net.core.wmem_default = 256960
*  net.core.wmem_max = 513920
*  net.core.netdev_max_backlog = 2000
*  net.core.somaxconn = 2048
*  net.core.optmem_max = 81920
*  net.ipv4.tcp_mem = 131072  262144  524288
*  net.ipv4.tcp_rmem = 8760  256960  4088000
*  net.ipv4.tcp_wmem = 8760  256960  4088000
*  net.ipv4.tcp_keepalive_time = 1800
*  net.ipv4.tcp_keepalive_intvl = 30
*  net.ipv4.tcp_keepalive_probes = 3
*  net.ipv4.tcp_sack = 1
*  net.ipv4.tcp_fack = 1
*  net.ipv4.tcp_timestamps = 1
*  net.ipv4.tcp_window_scaling = 1
*  net.ipv4.tcp_syncookies = 1
*  net.ipv4.tcp_tw_reuse = 1
*  net.ipv4.tcp_tw_recycle = 1
*  net.ipv4.tcp_fin_timeout = 30
*  net.ipv4.ip_local_port_range = 1024  65000
*  net.ipv4.tcp_max_syn_backlog = 2048

*  修改文件句柄数: vi /etc/security/limits.conf
*  `* soft nofile 200000`
*  `* hard nofile 200000`

修改以后保存，注销当前用户，重新登录，执行ulimit -a ,ok ,参数生效了：
## 放大系统栈空间
*  vi /etc/security/limits.conf --> `* soft stack 32768`
*  修改以后保存，注销当前用户，重新登录，执行ulimit -a ,ok ,参数生效了：
## 安装jdk
*  下载 https://download.oracle.com/otn-pub/java/jdk/12.0.1+12/jdk-12.0.1_linux-x64_bin.tar.gz[链接不一定有效]
*  tar  zxvf jdk-12.0.1_linux-x64_bin.tar.gz
*  ln -s /xxx/jdk1.8.0_65 /xxx/jdk
*  修改用户环境 vi /etc/profile
*  JAVA_HOME=/xxx/jdk
*  CLASSPATH=$CLASSPATH:$JAVA_HOME/lib/tools.jar:$JAVA_HOME/lib/dt.jar:.
*  PATH=$JAVA_HOME/bin:$PATH
*  export JAVA_HOME CLASSPATH PATH
*  ulimit -n 100000
*  使环境生效: source /etc/profile 或重新登录
## 安装zookeeper
*  下载 https://mirrors.tuna.tsinghua.edu.cn/apache/zookeeper/zookeeper-3.5.5/apache-zookeeper-3.5.5-bin.tar.gz
*   tar zxvf apache-zookeeper-3.5.5-bin.tar.gz
*   ln -s /xxx/apache-zookeeper-3.5.5-bin /xxx/zookeeper
*   mkdir /xxx/zookeeper/data; mkdir /xxx/zookeeper/datalog
*   vi /xxx/zookeeper/conf/zoo.cfg 内容如下:
*   tickTime=2000   
*   initLimit=5
*   syncLimit=2
*   dataDir=/xxx/zookeeper/data
*   dataLogDir=/xxx/zookeeper/dataLog
*   clientPortAddress=xxx.xxx.xxx.xxx
*   clientPort=2181
*   autopurge.snapRetainCount=20
*   autopurge.purgeInterval=24
*   server.1=xxx.xxx.xxx.xxx:2888:3888
*   server.2=yyy.yyy.yyy.yyy:2888:3888
*   server.3=zzz.zzz.zzz.zzz:2888:3888
*   在 /xxx/data 目录下，新建 myid 文件，内容为对应 server.1/server.2/server.3 中相应的数字，不同IP对应不同数字
##  启动zookeeper
*   注意在云服务器上，需要开通内网2181、2888、3888 tcp端口
*   cd /xxx/zookeeper/bin; ./zkServer.sh start
## 安装Kafka 
*  下载 https://mirrors.tuna.tsinghua.edu.cn/apache/kafka/2.3.0/kafka_2.12-2.3.0.tgz
*   tar zxvf kafka_2.12-2.3.0.tgz
## 修改二个启动脚本
*  vi bin/kafka-server-start.sh  -->
*  修改为: export KAFKA_HEAP_OPTS="-Xmx12G -Xms8G"
*  新增: export ISKAFKASERVER=true
*  vi bin/kafka-run-class.sh 
*  在文件最前面加入:
*  JAVA_HOME=/xxx/jdk
*  JMX_PORT=9988
*  JMX_REMOTE_PORT=$JMX_PORT
*  找到: JMX port to use
*  替换为：
*  JMX port to use 
*  if [ "x$ISKAFKASERVER" = "xtrue" ]; then 
*    JMX_REMOTE_PORT=$JMX_PORT 
*  else 
*    JMX_REMOTE_PORT=$CLIENT_JMX_PORT 
*  fi
*  if [ $JMX_REMOTE_PORT ]; then 
*    KAFKA_JMX_OPTS="$KAFKA_JMX_OPTS -Dcom.sun.management.jmxremote.port=$JMX_REMOTE_PORT" 
*  fi
*  查看 export KAFKA_JVM_PERFORMANCE_OPTS="-server -XX:+UseG1GC -XX:MaxGCPauseMillis=20 -XX:InitiatingHeapOccupancyPercent=35 -XX:+DisableExplicitGC -Djava.awt.headless=true"

## 配置kafka
*  vi xxxx/config/server.properties

## 启动kafka
*  ./bin/kafka-server-start.sh -daemon ./config/server.properties &

## 安装管理工具 kafka-manager-1.3.3.7-bin.zip
*  下载地址: https://codeload.github.com/yahoo/kafka-manager/zip/2.0.0.2
*   unzip kafka-manager-2.0.0.2.zip
*   ln -s /xxx/kafka-manager-2.0.0.2 /xxx/kafka-manager
*   cd /xxx/kafka-manager; vi ./conf/application.conf
*   修改以下内容:
*    kafka-manager.zkhosts="xxx.xxx.xxx.xxx:2181,yyy.yyy.yyy.yyy:2181,zzz.zzz.zzz.zzz:2181"
*    basicAuthentication.enabled=true
*    basicAuthentication.username="xx_admin_admin"
*    basicAuthentication.password="xxxxxxxx"
## 启动 kafka-manager
*   /xxx/kafka-manager/bin/kafka-manager -Dconfig.file=/xxx/kafka-manager/conf/application.conf -Dhttp.port=8080 &

## 命令行下部分管理指令
* 1、bin/kafka-topics.sh --describe --topic test --zookeeper 127.0.0.1:2181/kafka
* 2、bin/kafka-topics.sh --create --replication-factor 2 --partitions 10 --topic test --zookeeper 127.0.0.1:2181/kafka
* 3、bin/kafka-topics.sh –alter –partitions 20 –topic test --zookeeper 127.0.0.1:2181/kafka
* 4、bin/kafka-topics.sh --delete --topic ancdt-msg-push --zookeeper 127.0.0.1:2181/kafka
* 5、bin/kafka-topics.sh --list --zookeeper 127.0.0.1:2181/kafka
* 6、bin/kafka-run-class.sh kafka.tools.GetOffsetShell --topic msg-wx-opr --broker-list 10.226.0.222:9092
* 7、bin/kafka-consumer-groups.sh --describe --group msg_send --bootstrap-server 10.226.0.222:9092
* 8、bin/kafka-consumer-groups.sh --list --bootstrap-server 10.226.0.222:9092

## kafka运行指标
~~~
java -jar cmdline-jmxclient.jar -:- 0.0.0.0:9999 1>check_metrics 2>&1 查看当前kafka版本支持哪些监控指标

java -jar cmdline-jmxclient.jar -:- 0.0.0.0:9999 kafka.network:name=RequestQueueSize,type=RequestChannel Value >> temp 2>&1

java -jar cmdline-jmxclient.jar -:- 0.0.0.0:9999 kafka.server:name=TotalProduceRequestsPerSec,type=BrokerTopicMetrics OneMinuteRate >> temp 2>&1
java -jar cmdline-jmxclient.jar -:- 0.0.0.0:9999 kafka.server:name=TotalFetchRequestsPerSec,type=BrokerTopicMetrics OneMinuteRate >> temp 2>&1
java -jar cmdline-jmxclient.jar -:- 0.0.0.0:9999 kafka.server:name=FailedProduceRequestsPerSec,type=BrokerTopicMetrics OneMinuteRate >> temp 2>&1
java -jar cmdline-jmxclient.jar -:- 0.0.0.0:9999 kafka.server:name=FailedFetchRequestsPerSec,type=BrokerTopicMetrics OneMinuteRate >> temp 2>&1

java -jar cmdline-jmxclient.jar -:- 0.0.0.0:9999 kafka.network:name=RequestsPerSec,request=Produce,type=RequestMetrics OneMinuteRate >> temp 2>&1
java -jar cmdline-jmxclient.jar -:- 0.0.0.0:9999 kafka.network:name=LocalTimeMs,request=Produce,type=RequestMetrics 95thPercentile >> temp 2>&1
java -jar cmdline-jmxclient.jar -:- 0.0.0.0:9999 kafka.network:name=RemoteTimeMs,request=Produce,type=RequestMetrics 95thPercentile >> temp 2>&1
java -jar cmdline-jmxclient.jar -:- 0.0.0.0:9999 kafka.network:name=TotalTimeMs,request=Produce,type=RequestMetrics 95thPercentile >> temp 2>&1

java -jar cmdline-jmxclient.jar -:- 0.0.0.0:9999 kafka.network:name=RequestsPerSec,request=FetchConsumer,type=RequestMetrics OneMinuteRate >> temp 2>&1
java -jar cmdline-jmxclient.jar -:- 0.0.0.0:9999 kafka.network:name=LocalTimeMs,request=FetchConsumer,type=RequestMetrics 95thPercentile >> temp 2>&1
java -jar cmdline-jmxclient.jar -:- 0.0.0.0:9999 kafka.network:name=RemoteTimeMs,request=FetchConsumer,type=RequestMetrics 95thPercentile >> temp 2>&1
java -jar cmdline-jmxclient.jar -:- 0.0.0.0:9999 kafka.network:name=TotalTimeMs,request=FetchConsumer,type=RequestMetrics 95thPercentile >> temp 2>&1

java -jar cmdline-jmxclient.jar -:- 0.0.0.0:9999 kafka.server:name=MessagesInPerSec,type=BrokerTopicMetrics OneMinuteRate >> temp 2>&1
~~~