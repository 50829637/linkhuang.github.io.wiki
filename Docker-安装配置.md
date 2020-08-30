* 安装所需要软件包
> `yum install -y yum-utils device-mapper-persistent-data lvm2`
* 命令来设置稳定的仓库
> 1. 官方创库: yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
> 2. 阿里云:   yum-config-manager --add-repo http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo
> 3. 清华大学源: yum-config-manager --add-repo https://mirrors.tuna.tsinghua.edu.cn/docker-ce/linux/centos/docker-ce.repo
* 安装 docker Engine-Community 和 containerd:
> 1. yum install docker-ce docker-ce-cli containerd.io
* 启动 docker
> 1. systemctl start docker
* 运行 docker
> 1. docker run hello-world