 1) 安装golang
```
     cd /data/linkhuang/raft
     tar zxvf go1.11.5.linux-amd64.tar.gz;
     
     mkdir /data/linkhuang/raft/gowork
     
     vi /etc/profile
     export GOROOT=/data/linkhuang/raft/go
     export PATH=$PATH:$GOPATH/bin:$GOROOT/bin
     export GOPATH=/data/linkhuang/raft/gowork
		 
     source /etc/profile  #重新加载环境变量
     go version  #验证是否能正常运行，注意gcc版本，需要4.8及以上
```