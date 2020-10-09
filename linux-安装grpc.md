# 0、若报错：
```
A connection attempt failed because the connected party did not properly respond after a period of time, or established connection failed because connected host has failed to respond.
```
```
a、go env -w GOPROXY=https://goproxy.cn,direct
```

# 1、安装 golang，说见"安装go"
# 2、下载protobuf 3.13
```  
a、下载: wget -O protobuf-3.13.tar.gz https://codeload.github.com/protocolbuffers/protobuf/tar.gz/v3.13.0 
b、tar zxvf protobuf-3.13.tar.gz
c、ln -s /xxx/protobuf-3.13 /xxx/protobuf
d、cd protobuf
e、cd cmake
f、vi CMakeLists.txt
加入三行，编译静态库:
set(CMAKE_VERBOSE_MAKEFILE ON)
add_definitions("-fPIC")
option(protobuf_BUILD_TESTS "Build tests" OFF)
g、cmake -DCMAKE_INSTALL_PREFIX=/xxxx/protobuf ./
h、make & make install

编译动态库：
a、rm CMakeCache.txt
b、vi CMakeList.txt
   set(BUILD_SHARED_LIBS ON)
c、cmake -DCMAKE_INSTALL_PREFIX=/xxxx/protobuf ./
d、make & make install

加入环境变量：
vi /etc/profile
export PATH=/xxxx/protobuf/bin:$PATH
export LD_LIBRARY_PATH=/xxxx/protobuf/lib64:$LD_LIBRARY_PATH

使之生效：source /etc/profile
```
# 3、安装 grpc
``` 
a、cd $GOPATH/src/google.golang.org  (该目录没有的话就新建)
b、git clone https://github.com/grpc/grpc-go
c、mv ./grpc-go ./grpc
```

# 4、安装 genproto
```
a、cd $GOPATH/src/google.golang.org
b、git clone https://github.com/google/go-genproto
c、mv ./go-genproto ./genproto
```

# 2、安装 protoc 3.0及以上版本
 ```  go get -u github.com/golang/protobuf/proto ```
# 3、安装 protoc-gen-go
``` go get -u github.com/golang/protobuf/protoc-gen-go ```

# 4.0 用户环境
```
将$GOPATH/bin 加入到 /etc/profile
```
# 5、编写 proto文件,test.proto
```
syntax = "proto3";
// 定义包名
package test;

// 可以定义多个服务，每个服务内可以定义多个接口
service Waiter {
  // 定义接口 (结构体可以复用)
  // 方法 (请求消息结构体) returns (返回消息结构体) {}
  rpc DoMD5 (Req) returns (Res) {}
}

// 定义 Req 消息结构
message Req {
  // 类型 字段 = 标识号
  string jsonStr = 1;
}

// 定义 Res 消息结构
message Res {
  string backJson = 1;
}
// PS：jsonStr和backJson只是随手写的名字，并没有用json
```
# 6、生成go 服务端、客户端代码
```
  // protoc --go_out=plugins=grpc:{输出目录}  {proto文件}
  protoc --go_out=plugins=grpc:./test/ ./test.proto
```