# 1、安装 golang，说见"安装go"
# 2、安装 protoc 3.0及以上版本
 ```  go get -u github.com/golang/protobuf/proto ```
# 3、安装 protoc-gen-go
``` go get -u github.com/golang/protobuf/protoc-gen-go ```
# 4、安装 grpc
``` go get google.golang.org/grpc ```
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