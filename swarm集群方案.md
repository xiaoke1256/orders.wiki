### [Home](Home) >> [Docker相关笔记](Home) >> [docker 网络方案笔记](docker网络方案笔记) >> swarm集群方案

首先需要关闭IPv6，开启IPv4 Forward。

1. 创建一个swarm集群（其中192.168.xx.121是管理节点）：
```
docker swarm init --advertise-addr 192.168.xx.121
```
2. 加入集群命令（其中192.168.xx.121是管理节点）：
```
#必须在node节点上执行
docker swarm join --token SWMKM..... 192.168.xx.121:2377
```

3. 获取 token 命令
```
docker swarm join-token worker
```

4. 创建 overlay 网络
```
docker network create -d overlay --attachable my-overlay
```
如创建网络时指定ip地址范围如下执行：
```
docker network create --subnet=192.168.1.0/24 -d overlay --attachable my-overlay
```

5. 查询所有网络
```
docker network ls
```

6. 删除一个网络
```
docker network rm 61946e3f00aa
```

7. 删除一个swarm集群
```
#排空节点上的集群容器
docker node update --availability drain g36lvv23ypjd8v7ovlst2n3yt
#主动离开集群，让节点处于down状态
docker swarm leave
#删除指定节点 （管理节点上操作）
docker node rm g36lvv23ypjd8v7ovlst2n3yt
#管理节点，解散集群
docker swarm leave --force
```
启动docker-compose时不要忘记加 --compatibility 参数：
```
docker-compose --compatibility up -d
```

~~最终发现：只能在一个节点上创建网络，另一个节点无法发现此网络。~~

最终发现还是没有以集群方式启动。

参考：[https://www.jianshu.com/p/dcbfeff90f5a?mType=Group](https://www.jianshu.com/p/dcbfeff90f5a?mType=Group)