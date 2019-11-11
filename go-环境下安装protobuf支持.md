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