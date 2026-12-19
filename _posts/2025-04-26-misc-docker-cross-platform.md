---
title: "在Ubuntu arm64 上 docker运行 amd64 linux"
date: 2025-04-26 20:04:12 +0800
categories: ["misc"]
math: true
published: true
media_subpath: /assets/img/posts/misc
---

~~倒反天罡(bushi)~~

参考：
1.[在x86/amd64的机器上使用Docker运行arm64v8/ubuntu并安装ROS1](https://blog.csdn.net/weixin_44244400/article/details/140096248)


## 安装docker

arm 版本采用snap安装

`sudo snap install docker`.

启动，终止,重启

`sudo systemctl start/stop/restart snap.docker.dockerd`

用户组权限

`grep docker /etc/group` 检查用户组是否存在
`sudo groupadd docker` 增加用户组
`sudo usermod -aG docker $USER` 赋予权限

设置镜像

安装 vim `sudo apt install vim`
进入snap中的docker中的daemon.json

`cd /var/snap/docker/current/config`

编辑

```json
{
    "log-level":        "error",
    "storage-driver":   "overlay2",
    "registry-mirrors":[
        "https://docker.fxxk.dedyn.io",
        "https://docker.registry.cyou",
        "https://docker-cf.registry.cyou",
        "https://dockerpull.com",
        "https://dockerproxy.cn",
        "https://docker.1panel.live",
        "https://hub.rat.dev",
        "https://dhub.kubesre.xyz",
        "https://docker.hlyun.org",
        "https://docker.kejilion.pro",
        "https://registry.dockermirror.chttps://om",
        "https://docker.chenby.cn",
        "https://ccr.ccs.tencentyun.com",
        "https://hub.littlediary.cn",
        "https://hub.firefly.store",
        "https://docker.nat.tf",
        "https://hub.yuzuha.cc",
        "https://hub.crdz.gq",
        "https://noohub.ru",
        "https://docker.nastool.de",
        "https://hub.docker-ttc.xyz",
        "https://freeno.xyz",
        "https://docker.hpcloud.cloud",
        "https://dislabaiot.xyz",
        "https://docker.wget.at",
        "https://ginger20240704.asia",
        "https://lynn520.xyz",
        "https://doublezonline.cloud",
        "https://dockerproxy.com",
        "https://hub.xdark.top"
    ]
}
```

snap 安装后需要给予全部权限。

## 拉取镜像

```bash
docker pull --platform=linux/amd64 ubuntu:20.04
```

## arm 本机上进行qemu配置[^1]

```bash
sudo apt-get update
sudo apt-get install -y qemu-user-static
```

注册binfmt：

```bash
docker run --rm --privileged multiarch/qemu-user-static --reset -p yes
```

验证 QEMU 是否正确安装.

```bash
docker run --rm --privileged multiarch/qemu-user-static:register --reset
```

## 运行并且挂载

```bash
docker run --platform linux/amd64 -v 本机路径:容器内路径 --name ubuntu_demo_amd64 -it ubuntu:20.04
```

这样就进入了我们的容器内部。

![img](3143301-20250313124458454-2009077650.png)

在容器内部可以进行apt更新等操作。

## 重新进入容器

```bash
docker start ubuntu_demo_amd64
docker exec -it bash
```



[^1]: [在x86/amd64的机器上使用Docker运行arm64v8/ubuntu并安装ROS1](https://blog.csdn.net/weixin_44244400/article/details/140096248)

## Docker相关操作

拉取镜像：`docker pull --platform=linux/arm64 gcc:5.4.0`

创建，启动容器.

```bash
-d: 后台运行容器并返回容器 ID。
-it: 交互式运行容器，分配一个伪终端。
--name: 给容器指定一个名称。
-p: 端口映射，格式为 host_port:container_port。
-v: 挂载卷，格式为 host_dir:container_dir。
--rm: 容器停止后自动删除容器。
--env 或 -e: 设置环境变量。
--network: 指定容器的网络模式。
--restart: 容器的重启策略（如 no、on-failure、always、unless-stopped）。
-u: 指定用户。
```

[^2]: [docker、containerd、runc、shim... 容器技术名词全解析](https://blog.csdn.net/dillanzhou/article/details/116505401)

容器中的相关组件：docker、containerd、runc、shim[^2]

- dockerd是运行于服务器上的后台守护进程(daemon)，负责实现容器镜像拉去，容器创建容器运行等各类操作。具体针对容器的管理已经分离到containerd组件中，通过grpc接口来调用。
- containerd：后台守护进程，是真正实现容器创建、运行、销毁的操作的组件。
- runc：容器的底层功能，创建、运行等。runc通过调用内核接口为容器创建和管理cgroup，namespace等Linux内核功能，实现容器的核心特性。
- 可以将以上三个分别视为：功能抽象部分，接口封装部分和底层实现部分。
- 除了这些主要组件外，图中还有containerd-shim这个组件。containerd-shim位于containerd和runc之间，当containerd需要创建运行容器时，它没有直接运行runc，而是运行了shim，再由shim间接的运行runc。可以将其视为监视进程。
