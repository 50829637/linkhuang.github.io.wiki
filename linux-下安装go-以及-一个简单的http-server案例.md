# 安装golang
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
# 写一个 go mod 的Hello world
```
  mkdir /data/app; mkdir /data/app/src
  cd /data/app/src
  vi app.go    #注意这里的主程序文件名 与 /data/app 目录名一致， app.go 内容见下一章节
  go mod app init
  go mod tidy
  go build app.go   #此处会生成 app 执行程序
  # go mod tidy时，若是报：$GOPATH/go.mod exists but should not，则说明GOPATH路径与 app路径有重叠，导致不兼容，可以换一下GOPATH 或 项目路径
```
# app.go 内容如下：
```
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