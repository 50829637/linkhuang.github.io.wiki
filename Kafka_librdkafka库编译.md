# 下载 
  * wget https://github.com/edenhill/librdkafka/archive/v1.1.0.tar.gz
  * kafka库: wget http://mirrors.tuna.tsinghua.edu.cn/apache/kafka/2.3.0/kafka_2.12-2.3.0.tgz

# 编译librdkafka
  * tar zxvf ./librdkafka-1.1.0.tar.gz
  * cd /xxx/librdkafka-1.1.0;  ./configure --prefix=/xxxx/librdkafka1.1
  * vi ./mklove/Makefile.base
  * 设置 TOPDIR=/xxx/librdkafka-1.1.0
  * make
  * make install
# 