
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
    - [官方安装教程:](https://docs.docker.com/engine/installation/mac/)

```

```



- 方式2: homebrew 安装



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
