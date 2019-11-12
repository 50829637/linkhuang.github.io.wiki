# 下载地址:
> * http://mirror.bit.edu.cn/apache/zookeeper/zookeeper-3.4.6/zookeeper-3.4.6.tar.gz

# java环境准备：修改本人环境：vi ~/.bash_profile  修改所有人环境：vi /etc/profile
> * JAVA_HOME=/usr/java/jdk1.7.0_40
> * CLASSPATH=.:$JAVA_HOME/lib/tools.jar:$JAVA_HOME/lib/dt.jar
> * PATH=$JAVA_HOME/bin:$PATH
> * export JAVA_HOME CLASSPATH PATH
> * 使之生效 source ~/.bash_profile

# 安装指令：一台机器上部署了3个server
* 1、建立3个文件夹：
> * server1 server2 server3
> * mkdir server1 server2 server3
   
* 2、在每个服务目录下分别建立：
> * mkdir server1/data
> * mkdir server1/dataLog
> * mkdir server1/logs
> * mkdir server1/zookeeper-3.4.6   -----解压安装包后自动生成

* 3、进入data目录，创建myid文件，在里面输入服务的唯一码，比如1
> * cd server1/data
> * vi myid ---- 输入1，保存退出

* 4、进入server1/zookeeper-3.3.2/conf目录，创建zoo.cfg配置文件,也可以把zoo_sample.cfg拷贝成zoo.cfg
> * tickTime=2000
> * initLimit=5
> * syncLimit=2
> * dataDir=xxxx/zookeeper/server1/data
> * dataLogDir=xxx/zookeeper/server1/dataLog
> * clientPort=2181
> * clientPortAddress=127.0.0.1 (具体使用的IP地址，可选，不设的话，会绑定所有网卡)
> * server.1=127.0.0.1:2888:3888
> * server.2=127.0.0.1:2889:3889
> * server.3=127.0.0.1:2890:3890
> 		
> * 只是需要注意的是clientPort这个端口如果你是在1台机器上部署多个server,那么每台机器都要不同的clientPort，
> * 比如我server1是2181,server2是2182，server3是2183，dataDir和dataLogDir也需要区分下。 
> * 最后几行唯一需要注意的地方就是 server.X 这个数字就是对应 data/myid中的数字。
> * 你在3个server的myid文件中分别写入了1，2，3，那么每个server中的zoo.cfg都配server.1,server.2,server.3就OK了。
> * 因为在同一台机器上，后面连着的2个端口3个server都不要一样，否则端口冲突，其中第一个端口用来集群成员的信息交换，
> * 第二个端口是在leader挂掉时专门用来进行选举leader所用。

* 5、启动zookeeper
> * cd server1/zookeeper-3.3.2/bin
> * ./zkServer.sh start
> * 启动一个server,这时会报大量错误？其实没什么关系，
> * 因为现在集群只起了1台server，zookeeper服务器端起来会根据zoo.cfg的服务器列表发起选举leader的请求，
> * 因为连不上其他机器而报错，那么当我们起第二个zookeeper实例后，leader将会被选出，从而一致性服务开始可以使用，
> * 这是因为3台机器只要有2台可用就可以选出leader并且对外提供服务(2n+1台机器，可以容n台机器挂掉)。

*5.1 查看zookeeper当前机器角色
> * ./zkServer.sh status
	
* 6、客户端连接测试
*  cd server1/zookeeper-3.3.2/bin
*  ./zkCli.sh –server 127.0.0.1:2182

* 7、常用命令，命令行工具的一些简单操作如下：
> * 1. 显示根目录下、文件： ls / 使用 ls 命令来查看当前 ZooKeeper 中所包含的内容
> * 2. 显示根目录下、文件： ls2 / 查看当前节点数据并能看到更新次数等数据
> * 3. 创建文件，并设置初始内容： create /zk "test" 创建一个新的 znode节点“ zk ”以及与它关联的字符串
> * 4. 获取文件内容： get /zk 确认 znode 是否包含我们所创建的字符串
> * 5. 修改文件内容： set /zk "zkbak" 对 zk 所关联的字符串进行设置
> * 6. 删除文件： delete /zk 将刚才创建的 znode 删除
> * 7. 退出客户端： quit
> * 8. 帮助命令： help

* 8、客户端编程：
> * 1、编译zookeeper c库
> * 安装C API
> * 进入./zookeeper/src/c目录
> * ./configure
> * make
> * make install			
> * 编译的时候注意引入所在的头文件和动态库，默认安装时头文件在/usr/local/include/c-client-src中，动态库在/usr/local/lib中，使用多线程时注意-DTHREAD
   

*4.常见问题排查：
> * IPV6：经常遇到的一个问题，所有的服务都是正常安装，而且zk服务也启动正常；接下来教你排查zk问题，用netstat -anp |grep 2181;(如果没有修改端口的话)：a）。
> * 可以查看zk系统的链接是否正常；b）。绑定的IP是否是IPV4，目前Java环境，如果用"0.0.0.0"来绑定服务的话，默认绑定到IPV6上，所以你看到的listen状态为":::2181"，
> * 显然你用4段的IP死活连不上。

> * 解决办法：vim zkServer.sh；在start)部分找到“ nohup $JAVA "-Dzookeeper.log.dir=${ZOO_LOG_DIR}"”，给其添加一个选项"-Djava.net.preferIPv4Stack=true"，这样启动的时候就会自动绑定IPV4端的IP；hadoop启动时你是否也注意到这个问题了？
> * 同时，为了规范日志，需要在脚本头上添加一行ZOO_LOG_DIR="/cache/zk/"即可，具体的日志策略请修改conf/log4j.properties文件。   

* 10 zookeeper机器迁移
> * 先确认各台zookeeper上角色: ./zkServer.sh status
> * 添加新节点，并把服务启动，配置中可以踢删要“删除的节点”
> * 依次修改 follower 的配置文件，将“删除节点” 踢除，并添加新节点，并重启动zookeeper
> * ./zkServer.sh stop ./zkServer.sh start
