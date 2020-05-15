 1) 安装golang
```
     cd /data/xxx/raft
     tar zxvf go1.11.5.linux-amd64.tar.gz;
     
     mkdir /data/xxx/raft/gowork
     
     vi /etc/profile
     export GOROOT=/data/xxx/raft/go
     export GOPATH=/data/xxx/raft/gowork
     export PATH=$PATH:$GOPATH/bin:$GOROOT/bin
     
		 
     source /etc/profile  #重新加载环境变量
     go version  #验证是否能正常运行，注意gcc版本，需要4.8及以上
```