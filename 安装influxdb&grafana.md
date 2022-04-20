# 下载influxdb: wget https://www.influxdata.com/get-influxdb/`
# 安装:
* a、rpm -ivh influxdb-1.8.1.x86_64.rpm
* b、systemctl enable influxdb
* c、systemctl start influxdb`

#下载二进制文件: wget https://dl.influxdata.com/influxdb/releases/influxdb2-2.2.0-linux-amd64.tar.gz
#安装：
* a、tar zxvf influxdb2-2.2.0-linux-amd64.tar.gz
* b、ln -s /data/xxx/soft/influxdb2-2.2.0-linux-amd64 /data/xxxx/soft/influxdb
* c、cd /data/xxxx/soft/influxdb
* d、vi config.json
```
{
  "query-concurrency": 20,
  "query-queue-size": 15,
  "session-length": 120,
  "http-bind-address":":8086",
  "log-level":"info",
  "engine-path":"/data/xxxx/soft/influxdb/data" 
}
```
* e、启动：nohup /data/linkhuang/soft/influxdb/influxd --reporting-disabled > null 2>&1 &

# 修改配置：vi /etc/influxdb/influxdb.conf
# 启动：/usr/bin/influxd run
# 客户端连接
* influx -precision rfc3339 -host xxx.xxx.xxx.xx -port 8080
* create database db_name22020
* CREATE RETENTION POLICY "three_day_rp" ON "db_name22020" DURATION 30d REPLICATION 1 DEFAULT
* show retention policies on db_name22020
* DROP RETENTION POLICY "autogen" ON "db_name22020"

# 安装grafana
* a、下载Grafana包
* b、安装字体:yum install urw-fonts
* c、安装grafana: rpm -vih ...

# 修改配置：vi /etc/grafana/grafana.ini 
# 启动服务
* /bin/systemctl daemon-reload
* /bin/systemctl enable grafana-server.service
* /bin/systemctl start grafana-server.service  