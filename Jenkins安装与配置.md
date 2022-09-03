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

# 安装jenkins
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
yum install jenkins -y
rpm -ql jenkins

# 3、查看登录密码: http://ip:8080
cat /var/lib/jenkins/secrets/initialAdminPassword

# 4、启动jenkins:
java -DJENKINS_HOME=/home/jenkins -jar /usr/share/java/jenkins.war --webroot=/var/cache/jenkins/war --httpPort=8080 --logfile=/var/log/jenkins/jenkins.log 

# 待程序启动后，java会将war包，解压到/home/jenkins，按ctrl+c，需要修改二个文件：
```
# vi /home/jenkins/hudson.model.UpdateCenter.xml
# 将原来的 http://updates.jenkins.io/update-center.json 改成：https://mirrors.cloud.tencent.com/jenkins/updates/update-center.json
<?xml version='1.1' encoding='UTF-8'?>
<sites>
  <site>
    <id>default</id>
    <url>https://mirrors.cloud.tencent.com/jenkins/updates/update-center.json</url>
  </site>
</sites>
```
```
# vi /home/jenkins/hudson.model.UpdateCenter.xml
# 将原来的 http://updates.jenkins.io/update-center.json 改成：https://mirrors.cloud.tencent.com/jenkins/updates/update-center.json
<?xml version='1.1' encoding='UTF-8'?>
<sites>
  <site>
    <id>default</id>
    <url>https://mirrors.cloud.tencent.com/jenkins/updates/update-center.json</url>
  </site>
</sites>
```