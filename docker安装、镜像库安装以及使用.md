# 1、安装docker:
* yum remove docker docker-client docker-client-latest docker-common docker-latest docker-latest-logrotate docker-logrotate docker-engine
* yum install -y yum-utils
* yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
* yum install docker-ce docker-ce-cli containerd.io -y
* systemctl start docker

# 2、验证
* docker info  //查看docker本身的信息
* docker images //查看当前镜像信息

# 3、访问加速，默认情况下，所有docker镜像都是从hub.docker.com下载，国外访问较慢
* vi /etc/docker/daemon.json
* `
{"insecure-registries":["14.13.39.244"],"registry-mirrors":["https://b9pmyelo.mirror.aliyuncs.com"]}
`
* systemctl restart docker

# 4、制作镜像 -- dockfile模式
```
wget http://nginx.org/download/nginx-1.23.1.tar.gz

FROM    centos:7 
MAINTAINER xxx 
LABEL version="1.0" 
COPY nginx-1.23.1.tar.gz /tmp 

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

ENV PATH /usr/local/nginx/sbin:$PATH 
EXPOSE 80 
WORKDIR /home 

ENTRYPOINT ["nginx","-g","daemon off;"]
```
* docker build -t nginx:v5 -f ./nginx.dockfile .

# 5.1 搭建 harbor，镜像仓库管理工具
* harbor 下载地址: https://github.com/goharbor/harbor
* https://github.com/goharbor/harbor/releases/download/v2.4.3/harbor-offline-installer-v2.4.3.tgz
* 安装docker-compose: yum install docker-compose
* 下载 docker-compose : https://github.com/docker/compose/releases/download/v2.10.2/docker-compose-linux-x86_64

# 5.2 操作指令 
```shell
tar zxvf harbor-offline-installer-v2.4.3.tgz
cp harbor.yml.tmpl harbor.yml 
vi harbor.yml 

将 hostname 修改成 域名或IP地址，切记不能是 localhost 或 127.0.0.1 
注释掉：https相关的章节部分，修改超级用户密码 harbor_admin_password

./prepare 
./install.sh
docker-compose up -d  启动相关组件
http://ip  访问harbor
```
# 5.3 上传镜像到harbor
* 修改 /etc/docker/daemon.json, 加入: "insecure-registries":["14.13.39.244"]，使得docker访问它时走80端口
* docker login 14.13.39.244   输入: admin 密码：前面修改的密码
* 或者 docker login -u admin -p xxxx 14.13.39.244
* docker tar nginx:v5 14.13.39.244/library/nginx:v5
* docker push 14.13.39.244/library/nginx:v5
