# 下载influxdb
`1、https://www.influxdata.com/get-influxdb/`
`安装:
# a、rpm -ivh influxdb-1.8.1.x86_64.rpm
# b、systemctl enable influxdb
# c、systemctl start influxdb`

# 修改配置
  vi /etc/influxdb/influxdb.conf
# 启动
   /usr/bin/influxd run
#客户端连接
  influx -precision rfc3339 -host 10.193.14.38 -port 8080
  create database monitor_data_202099
  CREATE RETENTION POLICY "three_day_rp" ON "monitor_data_202099" DURATION 30d REPLICATION 1 DEFAULT
  show retention policies on monitor_data_202099
  DROP RETENTION POLICY "autogen" ON "monitor_data_202099"

# 安装grafana
  a、下载Grafana包
  b、安装字体:yum install urw-fonts
  c、安装grafana: rpm -vih ...
# 修改配置
  vi /etc/grafana/grafana.ini 
# 启动服务
  /bin/systemctl daemon-reload
  /bin/systemctl enable grafana-server.service
  /bin/systemctl start grafana-server.service  