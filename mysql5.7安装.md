# 依懒:
   * boost-1.59.0 
## 安装boost
   * tar zxvf boost_1_59_0.tar.gz
   * ./bootstrap.sh --with-libraries=all --with-toolset=gcc
   * ./b2 install
   
## 依懒 ncurses-devel
   * yum install ncurses-devel
   
# 添加用户
   * groupadd mysql
   * useradd -r -g mysql mysql
   
# 数据文件目录
   * mkdir /data/mysql/data
   * chown -R mysql:mysql /data/mysql
   * chmod -R 755 /data/mysql
   
# 解压 mysql-5.7.11.tar.gz
   * tar zxvf  mysql-5.7.11.tar.gz
   * cd mysql-5.7.11   
   * cmake ./
   * make 
   * make install

# 修改 my.cnf 
   
      
# 初始化:
   * /usr/local/mysql/bin/mysqld --initialize --user=mysql --datadir=/data/mysql/data --basedir=/usr/local/mysql
   * 然后搜索： grep generated /data/mysql/data/mysql-error.log 找到密码

   * 登录时报:"密码过期" 解决办法:
   * killall -9 mysqld_safe
   * killall -9 mysqld
   
   * vi /etc/my.cnf　　    
   * [mysqld]　　    
   * skip-grant-tables=1
   
   * 重新启动: /usr/local/mysql/bin/mysqld_safe --skip-grant-tables &
   * 修改密码,客户端登录: 
   *  mysql -uroot -h127.0.0.1 
   *  use mysql;
   *  update user set authentication_string = password('123456'), password_expired = 'N', password_last_changed = now() where user = 'root';
      
   * vi /etc/my.cnf
   * 将 "skip-grant-tables=1"  删除，重启mysql.
   