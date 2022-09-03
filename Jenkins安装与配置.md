# 1、安装git:
```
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