1、单独安装protobuf3.0
```
a、tar zxvf protobuf-3.0.xxx.tar.gz
b、cd protobuf-3.0.xxx
c、cd cmake
d、vi CMakeLists.txt
加入三行，编译静态库:
set(CMAKE_VERBOSE_MAKEFILE ON)
add_definitions("-fPIC")
option(protobuf_BUILD_TESTS "Build tests" OFF)
e、cmake -DCMAKE_INSTALL_PREFIX=/xxxx/soft/protobuf3.0 ./
f、make & make install

编译动态库：
a、rm CMakeCache.txt
b、vi CMakeList.txt
   set(BUILD_SHARED_LIBS ON)
c、cmake -DCMAKE_INSTALL_PREFIX=/xxxx/soft/protobuf3.0 ./
d、make & make install

加入环境变量：
vi /etc/profile
export PATH=/xxxx/soft/protobuf3.0/bin:$PATH
export LD_LIBRARY_PATH=/xxxx/soft/protobuf3.0/lib64:$LD_LIBRARY_PATH

使之生效：source /etc/profile
```

2、安装protoc-gin-go
```
cd $GOPATH
go get -u github.com/golang/protobuf/protoc-gen-go
cd  github.com/golang/protobuf/protoc-gen-go
go  build
go  install
注意，如此安装后，会在$GOPATH/bin 产生 protoc-gen-go.exe 文件
建议将它加入PATH目录
vi /etc/profile
export PATH=/xxxx/soft/protobuf3.0/bin:$GOPATH/bin:$PATH
```

3、将xxx.proto生成go代码
```
cd 到相应的目录
protoc  --go_out=./  ./xxxx.proto
```