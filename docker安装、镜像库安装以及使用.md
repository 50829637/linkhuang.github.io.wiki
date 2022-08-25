# 1、安装docker:
* yum remove docker docker-client docker-client-latest docker-common docker-latest docker-latest-logrotate docker-logrotate docker-engine
* yum install -y yum-utils
* yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
* yum install docker-ce docker-ce-cli containerd.io

# 2、验证
* docker info  //查看docker本身的信息
* docker images //查看当前镜像信息

# 3、访问加速，默认情况下，所有docker镜像都是从hub.docker.com下载，国外访问较慢
* vi /etc/docker/daemon.json
* `
{"insecure-registries":["140.143.39.244"],"registry-mirrors":["https://b9pmyelo.mirror.aliyuncs.com"]}
`
* systemctl restart docker

# 4、