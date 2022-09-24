 1) 安装golang
```
     cd /data/soft
     wget https://golang.google.cn/dl/go1.19.1.linux-amd64.tar.gz
     tar zxvf go1.19.1.linux-amd64.tar.gz
     
     mkdir /data/gowork
     
     vi /etc/profile
     export GOROOT=/data/soft/go
     export GOPATH=/data/gowork
     export PATH=$PATH:$GOPATH/bin:$GOROOT/bin
     
     source /etc/profile  #重新加载环境变量
     go version  #验证是否能正常运行，注意gcc版本，需要4.8及以上
     go env -w GOPROXY=https://goproxy.cn,direct  #go mod时代理加速
```