# 系统要求
1. linux 以及 linux 沿伸系统
2. 判断系统是否支持SSE4_2：grep -q sse4_2 /proc/cpuinfo && echo "SSE 4.2 supported" || echo "SSE 4.2 not supported"

# 下载rpm包: https://repo.yandex.ru/clickhouse/rpm/stable/x86_64/
1. clickhouse-client-21.4.6.55-2.noarch.rpm
2. clickhouse-common-static-21.4.6.55-2.x86_64.rpm
3. clickhouse-common-static-dbg-21.4.6.55-2.x86_64.rpm
4. clickhouse-server-21.4.6.55-2.noarch.rpm

# 安装指令
1. rpm -vih clickhouse-common-static-21.4.6.55-2.x86_64.rpm
2. rpm -vih clickhouse-common-static-dbg-21.4.6.55-2.x86_64.rpm
3. rpm -vih clickhouse-client-21.4.6.55-2.noarch.rpm
4. rpm -vih clickhouse-server-21.4.6.55-2.noarch.rpm

# 查看clickhouse用户是否自动创建
1. cat /etc/passwd |grep clickhouse

#修改配置文件
