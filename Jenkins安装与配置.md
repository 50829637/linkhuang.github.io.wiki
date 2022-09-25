# 安装git - git服务器(192.168.0.115)
```
root帐户
cat /etc/redhat-release
yum install git -y 
useradd git
passwd git
su - git
mkdir repos
mkdir repos/app.git
cd repos/app.git
git --bare init
ls -a
```
# 安装git - git客户端机器(192.168.0.27)
```
root 帐户
yum install git -y 
mkdir test
cd test
git clone git@192.168.0.115:/home/git/repos/app.git
cd app
echo "<h1>hello</h1>" > index.htm
git config --global user.name "link"
git config --global user.email "link@qq.com"
git add .
git status
git commit -t "one"
git push origin master
```

# 免密提交代码配置：
```
#其它机器: root帐户
mkdir test2
cd test2
ssh-keygen
cat ~/.ssh/id_rsa.pub 
ssh-copy-id -i ~/.ssh/id_rsa.pub git@192.168.0.115  #复制公钥内容
```
```
#git server机器：git帐户(**采用ssh-copy-id不需要参步骤，了解就好**)
su - root
more /etc/ssh/sshd_config  #找到公钥存放文件 -->  AuthorizedKeysFile  .ssh/authorized_keys

su - git 
mkdir .ssh
chmod 700 .ssh/
vi .ssh/authorized_keys  #贴入公钥
chmod 600 .ssh/authorized_keys 
```
```
#测试能否免密下载: 其他机器
root 帐户
git clone git@192.168.0.115:/home/git/repos/app.git
```

# 安装jenkins (192.168.0.115)
```
# 1、安装JDK11
wget https://d6.injdk.cn/openjdk/openjdk/11/openjdk-11+28_linux-x64_bin.tar.gz
tar zxvf ./openjdk-11+28_linux-x64_bin.tar.gz 
ln -s /home/jdk-11 /home/jdk

vi /etc/profile
# 加入以下内容
export JAVA_HOME=/home/jdk
export CLASSPATH=$CLASSPATH:$JAVA_HOME/lib/tools.jar:$JAVA_HOME/lib/dt.jar:.
export PATH=$JAVA_HOME/bin:$PATH

source /etc/profile
```
```
# 2、安装jenkins rpm包
# 下载 yum 的jenkins的安装源
wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key
yum install fontconfig -y
yum install jenkins -y
rpm -ql jenkins

# 3、启动jenkins:
java -DJENKINS_HOME=/home/jenkins -jar /usr/share/java/jenkins.war --webroot=/var/cache/jenkins/war --httpPort=8080 --logfile=/var/log/jenkins/jenkins.log 

# 4、查看登录密码，在 http://ip:8080 的时侯使用
cat /var/lib/jenkins/secrets/initialAdminPassword


# 待程序启动后，java会将war包，解压到/home/jenkins，按ctrl+c，需要修改二个文件：
```
```
# vi /home/jenkins/hudson.model.UpdateCenter.xml
# 将原来的 http://updates.jenkins.io/update-center.json 改成：https://mirrors.tuna.tsinghua.edu.cn/jenkins/updates/update-center.json
<?xml version='1.1' encoding='UTF-8'?>
<sites>
  <site>
    <id>default</id>
    <url>https://mirrors.tuna.tsinghua.edu.cn/jenkins/updates/update-center.json</url>
  </site>
</sites>
```
```
# vi /home/jenkins/updates/default.json
# 将文件内容： www.google.com 修改为： www.baidu.com
# 将文件内容： updates.jenkins.io/download 全部 修改为 : mirrors.tuna.tsinghua.edu.cn/jenkins
:%s/updates.jenkins.io\/download/mirrors.tuna.tsinghua.edu.cn\/jenkins/g
# 注意，jenkins在运作过程似乎会覆盖这个替换，当发现不能下载插件时，需要重新替换，再重启下
```
```
# jenkins仍旧会有请求访问 updates.jenkins.io ，导致下载慢或无法访问，而国内相关镜像是存在的，需要在 jenkins服务器上，将所有发updates.jenkins-ci.org、updates.jenkins.io的请求，转发至127.0.0.1，本机安装nginx反向代理，将"/download/plugins"类型的请求，转发到 清华镜像网站，或腾讯的网站

# vi /etc/hosts，追加一行：
127.0.0.1 updates.jenkins-ci.org updates.jenkins.io

# 本机安装nginx
1、yum install gcc-c++ -y && yum install -y pcre pcre-devel -y && yum install -y zlib zlib-devel -y 
2、yum install -y openssl openssl-devel -y
3、wget http://nginx.org/download/nginx-1.23.1.tar.gz
4、tar zxvf ./nginx-1.23.1.tar.gz
5、mkdir /home/nginx
6、cd nginx-1.23.1
7、./configure --prefix=/home/nginx
8、make & make install

# 配置nginx 反向代理，将本地请求转发至 清华源
1、cd /home/nginx/conf
2、vi nginx.conf
在 "server {" 章节编辑内容: 
location /download/plugins
{
	proxy_set_header Host mirrors.tuna.tsinghua.edu.cn;
	rewrite ^/download/plugins/(.*)$ /jenkins/plugin/$1 break;
	proxy_pass http://mirrors.tuna.tsinghua.edu.cn;
}
3、启动nginx: cd /home/nginx/sbin; ./nginx & 
```

```
# 启动 jenkins
java -DJENKINS_HOME=/home/jenkins -jar /usr/share/java/jenkins.war --webroot=/var/cache/jenkins/war --httpPort=8080 --logfile=/var/log/jenkins/jenkins.log 

# 配置 jenkins
http://192.168.0.115:8080 
# 查看密码: cat /var/lib/jenkins/secrets/initialAdminPassword
# 按提示进行就好
```

```
# 界面汉化
1、进入插件界面，选择：Localization: Chinese (Simplified) 
2、安装完成后，重启jenkins: http://ip:port/restart
```

```
# 当使用master - slave 模式时，在master上可以编译，而在slave上不能编译时，大概率是slave机器无法免密登录到git server，需要将slave机器的root帐户公钥放到 git server机器的 authorized_keys，操作过程如第一步。
# 使用 master - slave模式时，需要安装 ssh build agent插件。
```

```
# 一个简单构建、打包成docker、发布到harbor的脚本
echo "hello world"
echo ${branch}
echo "hello 27"

export  GOROOT=/home/go
export  GOPATH=/home/build
go env -w GOPROXY=https://goproxy.cn,direct

cd src
go mod tidy
go build app.go
echo "go build finished"

echo "begin make docker's image"
docker build -t app:${BUILD_NUMBER} -f ./app.dockerfile . 

echo "app:${BUILD_NUMBER} build finished, pushing harbor"
docker login -u admin -p xxxx(密码)  192.168.0.115
docker tag app:30 192.168.0.115/library/app:${BUILD_NUMBER}
docker push 192.168.0.115/library/app:${BUILD_NUMBER}

echo "app:${BUILD_NUMBER} push harbor -> succed."
```
```
# app.dockerfile
FROM    centos:7 
MAINTAINER link 
LABEL version="1.0" 
COPY app /usr/local/bin

ENV PATH /usr/local/bin:$PATH 
EXPOSE 8090
WORKDIR /home

ENTRYPOINT ["app"]
CMD ["8090"]
```
```
# app.go 示例代码
package main

import (
	"fmt"
	"net/http"
	"os"
	"time"
)

type HttpServer struct {
}
func (svr * HttpServer)ServeHTTP(w http.ResponseWriter, r *http.Request) {
	w.Write([]byte("hello world"))
	fmt.Printf("server be called.\n")
	return
}

func main() {
	if len(os.Args) < 2 {
		fmt.Printf("please run: %s ip:port", os.Args[0])
		return
	}
	listenAddr := os.Args[1]

	httpSvr := &http.Server{
		Addr: listenAddr,
		ReadTimeout: time.Duration(10) * time.Second,
		WriteTimeout: time.Duration(10) * time.Second,
		MaxHeaderBytes: int(10240000),
	}
	http.Handle("/", &HttpServer{})

	//mLog.Fatal(server.server.ListenAndServeTLS("cert.pem", "key.pem"))
	err := httpSvr.ListenAndServe()
	if err != nil {
		fmt.Printf("ListenAndServe failed, errmsg:[%s].\n", err.Error())
		return
	}

	fmt.Printf("http server exited.\n")
	return
}
```