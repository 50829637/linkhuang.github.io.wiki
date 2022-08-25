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

# 4、制作镜像 -- dockfile模式
`FROM    centos:7 \
MAINTAINER linkhuang \
LABEL version="1.0" \
COPY nginx-1.23.1.tar.gz /tmp \

RUN yum install gcc-c++ -y && \
                yum install -y pcre pcre-devel -y && \
                yum install -y zlib zlib-devel -y && \
                yum install -y openssl openssl-devel -y && \
                mkdir /usr/local/nginx

RUN cd /tmp && \
          tar zxvf ./nginx-1.23.1.tar.gz && \
          cd /tmp/nginx-1.23.1 && \
          ./configure --prefix=/usr/local/nginx && \
          make && \
          make install

ENV PATH /usr/local/nginx/sbin:$PATH \
EXPOSE 80 \
WORKDIR /home \

ENTRYPOINT ["nginx","-g","daemon off;"]`