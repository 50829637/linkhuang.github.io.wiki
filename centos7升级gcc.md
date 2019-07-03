````　　
# 1、下载: yum install gcc; yum install gcc-c++; yum install glibc-static; 
# 2、安装：
   * a) tar zxvf 
   * b) ./contrib/download_prerequisites
   * c) ./configure --prefix=/usr --enable-checking=release --enable-languages=c,c++ --disable-multilib
   * d) make -j9
   * e) make install
# 3、验证
   * gcc -v

# 默认情况下，CentOS 7.2预装的gcc版本是4.8.x，通过执行命令 gcc -v 可以看到，
# 一般情况下这个版本的编译器已经满足需要了，但是某些特殊的时候为了支持C++更高的特性，
# 需要对gcc编译器的版本进行升级，比如安装最新的Mariadb 10的时候，就需要使用高版本的gcc，具体升级过程如下：

　　首先去官网下载gcc的高版本安装包，镜像列表是：https://gcc.gnu.org/mirrors.html 进入后选择其中的镜像站，下载gcc即可，我这里要从4.8升级到4.9，所以这里下载的版本是4.9.3 下载地址是：http://fr.mirror.babylon.network/gcc/releases/gcc-4.9.3/ 下载其中的包为：gcc-4.9.3.tar.bz2

　　下载之后上传至Linux准备安装，如果此时直接进行编译安装，此时gcc会报出错误：configure: error: Building GCC requires GMP 4.2+, MPFR 2.4.0+ and MPC 0.8.0+. 也就是说安装该版本的GCC 需要GMP 版本 >= 4.2 MPFR版本 >= 2.4.0 MPC版本 >= 0.8.0 这3个依赖缺一不可，并且这3个依赖之间也具有相互依赖关系，即gmp独立安装，mpfr依赖于gmp，mpc依赖于gmp和mpfr，虽然执行gcc目录下的： ./contrib/download_prerequisites 可以解决依赖问题，但是一般国内下载速度比较慢，所以这里手动安装如下三个依赖：

　　这三个依赖分别是：gmp,mpfr和mpc，下载地址分别如下：

　　　　gmp：http://ftp.gnu.org/gnu/gmp/

　　　　mpfr(GNU镜像)：http://ftp.gnu.org/gnu/mpfr/ 或者官网:http://www.mpfr.org/mpfr-current/

　　　　mpc：http://ftp.gnu.org/gnu/mpc/

　　三个软件包具体版本分别是：gmp-5.0.1.tar.gz，mpfr-3.1.5.tar.gz，mpc-1.0.3.tar.gz

　　首先安装gmp，命令如下：

复制代码
tar -xvzf gmp-5.0.1.tar.gz
cd gmp-5.0.1/
mkdir temp
cd temp/
../configure --prefix=/usr/local/gmp-5.0.1
make
make install
复制代码
　　这样就安装好了，注意：编译时建议指定安装位置，以便后面加载依赖，这里是/usr/local下

　　然后安装mpfr，命令如下:

复制代码
tar -xvzf mpfr-3.1.5.tar.gz
cd mpfr-3.1.5/
mkdir temp
cd temp/
../configure --prefix=/usr/local/mpfr-3.1.5 --with-gmp=/usr/local/gmp-5.0.1
make
make install
复制代码
　　到这里mpfr安装完毕，并且必须添加--with-gmp导入gmp依赖，如果不加这个参数也会安装成功，但是后面安装GCC会报一个内部依赖的错误，如果这里不加会很麻烦，然后再安装mpc，命令如下：

复制代码
tar -xvzf mpc-1.0.3.tar.gz
cd mpc-1.0.3/
mkdir temp
cd temp/
../configure --prefix=/usr/local/mpc-1.0.3 --with-gmp=/usr/local/gmp-5.0.1 --with-mpfr=/usr/local/mpfr-3.1.5
make
make install
复制代码
　　同样一定要加上依赖的参数，现在mpc也安装完毕，然后执行 vim /etc/profile 编辑环境变量配置文件，直接在文件最后添加一行下面的变量：

export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/mpc-1.0.3/lib:/usr/local/gmp-5.0.1/lib:/usr/local/mpfr-3.1.5/lib
　　上面的路径要和实际安装时编译的路径一致，保存并退出后，执行 source /etc/profile 使环境变量生效

　　最后就可以开始安装gcc了，安装过程如下：

tar -jxvf gcc-4.9.3.tar.bz2
cd gcc-4.9.3/
mkdir output
cd output/
../configure --disable-multilib --enable-languages=c,c++ --with-gmp=/usr/local/gmp-5.0.1 --with-mpfr=/usr/local/mpfr-3.1.5 --with-mpc=/usr/local/mpc-1.0.3
　　然后开始编译并且安装：

make -j4
make install
　　make过程时间非常长，根据计算机配置不同，时间有所差别，一般来说半个小时到一个多小时都是正常的，因为gcc编译器相对来说还是比较庞大的一个项目的，安装成功之后执行 gcc -v 或者 gcc --version 查看新的版本信息如下：

　　

　　可以看到，新的gcc版本4.9.3已经生效了，现在gcc升级就完成了