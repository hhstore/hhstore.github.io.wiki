
# Docker

## Mac 使用 docker

- 当前版本: 

```
➜  ~ docker version

Client:
 Version:      1.10.2
 API version:  1.22
 Go version:   go1.5.3
 Git commit:   c3959b1
 Built:        Mon Feb 22 22:37:33 2016
 OS/Arch:      darwin/amd64

Server:
 Version:      1.10.3
 API version:  1.22
 Go version:   go1.5.3
 Git commit:   20f81dd
 Built:        Thu Mar 10 21:49:11 2016
 OS/Arch:      linux/amd64
 
```

### 安装:

- 方式1: 官网下载安装包
    - [github-下载bin包](https://github.com/docker/docker/releases)
    - [官方安装教程:](https://docs.docker.com/engine/installation/mac/)


- 方式2: homebrew 安装:


```
brew install docker

```

### 使用:

- 官方安装包, 提供一个 "docker quickstart terminal" APP,
- 点击, 自动打开已初始化docker环境的终端.


```


```

### docker-machine 使用:

```
docker-machine ls         # 列出 docker 虚拟机
docker-machine rm         # 删除一个 docker machine
docker-machine -h         # 查看帮助中其他选项


```

### 常用操作:

```bash

docker run hello-world    # 测试 docker 安装正常


```


### docker 脚本:

- 更新宿主机Linux 内核:

```
#!/usr/bin/env bash
sudo apt-get update
sudo apt-get install linux-image-generic-lts-trusty
sudo reboot

```


- build image:

```bash
#!/usr/bin/env bash

IMAGE_NAME="qd-serbase:20160308"    # 镜像命名,指定tag


# 创建镜像
sudo docker build -t ${IMAGE_NAME} .

# 删除依赖层
#sudo docker build --rm -t ${IMAGE_NAME} .


```

- save or load:

```
#!/usr/bin/env bash

#########################################################
#
# 本地分发Docker-image:
#
# 打包image, 如果比较大,要耐心等一会.
# docker save codebox > ~/codebox.tar.gz
#
# 解压并装载image
# docker load < ~/codebox.tar.gz
#
# 查看导入成功
# docker images
#
# 运行image
# sudo docker run -i -t codebox /bin/bash
#########################################################

image_name="qd-serbase:20151225"
tag="qd-serbase:20151225"
pack_name="./${tag}.tar.gz"


docker save ${image_name} > ${pack_name}


# docker save  qd-serbase:20151225 > ./qd-serbase:20151225.tar.gz


```





- run:

```
#!/usr/bin/env bash


# 方式1: 更改数据库分卷目录, 后台运行
#docker run -d \
#        --name qdsb03 \
#        -v /data/db-qdfm:/data/db \
#        -v /var/www/qdingfm:/var/www/qdfm_server \
#        -v /var/www/qdfm/media:/var/www/media \
#        -p 8001:8001 \
#        -p 9001:9001 \
#        qd-serbase:20151225


docker run -d \
        --name qdsb05 \
        -v /var/www/qdfm/data/db:/data/db \
        -v /var/www/qdfm/:/var/www/qdfm/ \
        -p 8000:8000 \
        -p 9001:9001 \
        qd-serbase:20160308



## 方式2: 更改数据库分卷目录, 交互运行
#docker run -it \
#        --name qdsb03 \
#        -v /data/db-qdfm:/data/db \
#        -v /var/www/qdingfm:/var/www/qdfm_server \
#        -v /var/www/qdfm/media:/var/www/media \
#        -p 8001:8001 \
#        -p 9001:9001 \
#        qd-serbase:20151225




# 测试 python 服务器正常
# curl http://127.0.0.1:8001
#
# 测试 mongodb 连接正常
# curl http://127.0.0.1:8001/remote/channel.Api.get_channels/?_params={%22channel_id%22:%220003%22}


```





### 卸载:

- [官方卸载教程:](https://docs.docker.com/engine/installation/mac/)

```

$ docker-machine ls
NAME                ACTIVE   DRIVER       STATE     URL                         SWARM
dev                 *        virtualbox   Running   tcp://192.168.99.100:2376
my-docker-machine            virtualbox   Stopped
default                      virtualbox   Stopped


$ docker-machine rm dev
Successfully removed dev

Removing a machine deletes its VM 
from VirtualBox and from the ~/.docker/machine/machines directory.


Remove the Docker Quickstart Terminal 
and Kitematic from your “Applications” folder.


Remove the docker, docker-compose, and docker-machine commands 
from the /usr/local/bin folder.

$ rm /usr/local/bin/docker


Delete the ~/.docker folder from your system.



```
