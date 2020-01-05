Docker笔记
===
1. 修改docker配置：

在/etc/docker/目录下创建文件daemon.json，内容如下：
```
{
  "registry-mirrors": ["https://docker.mirrors.ustc.edu.cn/"],
  "insecure-registries": ["repo.orders.com:5000"]
}
```
2. docker仓库，开始即启动的命令：
```
sudo docker run -d -v /registry:/var/lib/registry -p 5000:5000 --restart=always /
 --name registry registry:2
```
3. 从Dockerfile文件构建镜像:
```
sudo docker build -t repo.orders.com:5000/orders/base_web:1.0.0 / 
  -t repo.orders.com:5000/orders/base_web:latest . 

sudo docker build -t repo.orders.com:5000/orders/product:1.1.2 / 
  -t repo.orders.com:5000/orders/product:latest . 

sudo docker build -t repo.orders.com:5000/3rdpay/3rdpay:1.1.3 /
  -t repo.orders.com:5000/3rdpay/3rdpay:latest . 
```
4. 将镜像上传至docker库中:
```
sudo docker push repo.orders.com:5000/orders/base_web:latest
```

5. 以Docker容器方式运行一个war包：
```
sudo docker run --env EXT_JAVA_OPTS="-Dserver.port=8084" /
 -d -p 8084:8080 /
 --add-host db1.orders.com:192.168.xx.1 /
 --add-host redis:192.168.xx.100 /
 --add-host p.es:192.168.xx.100 /
 --add-host zk1:192.168.xx.100 /
 --add-host peer1:192.168.xx.121 /
 --add-host peer2:192.168.xx.122 /
 --restart=always /
 repo.orders.com:5000/orders/product

sudo docker run --env EXT_JAVA_OPTS="-Dserver.port=8082" /
 -d -p 8082:8080 /
 --add-host db1.orders.com:192.168.xx.1 /
 --add-host redis:192.168.xx.100 /
 --add-host p.es:192.168.xx.100 /
 --add-host zk1:192.168.xx.100 / 
 --add-host peer1:192.168.xx.121 /
 --add-host peer2:192.168.xx.122 /
 --restart=always repo.orders.com:5000/3rdpay/3rdpay

sudo docker run --env EXT_JAVA_OPTS="-Dserver.port=8081" /
 -d -p 8081:8080 /
 --add-host db1.orders.com:192.168.xx.1 /
 --add-host redis:192.168.xx.100 /
 --add-host p.es:192.168.xx.100 /
 --add-host zk1:192.168.xx.100 /
 --add-host peer1:192.168.xx.121 /
 --add-host peer2:192.168.xx.122 /
 --restart=always repo.orders.com:5000/orders/orders

sudo docker run --env EXT_JAVA_OPTS="-Dserver.port=8080" /
 -d -p 8080:8080 /
 --add-host db1.orders.com:192.168.xx.1 /
 --add-host redis:192.168.xx.100 /
 --add-host p.es:192.168.xx.100 /
 --add-host zk1:192.168.xx.100 /
 --add-host peer1:192.168.xx.121 /
 --add-host peer2:192.168.xx.122 /
 --restart=always repo.orders.com:5000/orders/product-search

sudo docker run --env EXT_JAVA_OPTS="-Dserver.port=8085" /
 -d -p 8085:8080 /
 --add-host db1.orders.com:192.168.xx.1 /
 --add-host redis:192.168.xx.100 /
 --add-host p.es:192.168.xx.100 /
 --add-host zk1:192.168.xx.100 /
 --add-host peer1:192.168.xx.121 /
 --add-host peer2:192.168.xx.122 /
 --restart=always repo.orders.com:5000/orders/orders-task

sudo docker run --env EXT_JAVA_OPTS="-Dspring.profiles.active=peer2" /
 -d -p 8762:8080 /
 --add-host db1.orders.com:192.168.xx.1 /
 --add-host redis:192.168.xx.100 /
 --add-host p.es:192.168.xx.100 /
 --add-host zk1:192.168.xx.100 /
 --add-host peer1:192.168.xx.121 /
 --add-host peer2:192.168.xx.122 /
 --restart=always repo.orders.com:5000/orders/discovery

```

docker 网络方案笔记
===
docker网络方案中overlay方案是专门为跨主机问题二设计的。
overlay 网络方案中又包括两种方案：swarm集群 和 libnetwork的Overlay网络。其中后者需要一个健值数据库；前者似乎无法与docker-compose相配合。

## swarm集群方案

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

## libnetwork的Overlay网络方案

1. 先安装一个consul键值数据库,这里就直接用镜像来启动.这里为了验证只装一台.
```
docker run -d --network host -h consul --name=consul --restart=always -e CONSUL_BIND_INTERFACE=ens33 consul:1.5.2
```
注意ens33是网卡名.

然后用浏览器地址栏输入“192.168.xx.121:8500”验证安装结果.

2. 编辑/etc/docker/daemon.json文件，在json结构中添加以下内容：
```
 "cluster-store":"consul://192.168.xx.121:8500",
 "cluster-advertise":"ens33:2375"
```
然后重启服务：`$ sudo systemctl daemon-reload && sudo systemctl restart docker`.

两台机器都要如此操作一遍.

3. 创建 overlay 网络
在其中一台机器上执行.
```
$ sudo docker network create -d overlay my_overlay
```

4. 检查是否创建成功
在任意一台机器上执行.
```
$ sudo docker network list
```
发现名为my_overlay的网络已经创建.

参考：[https://www.cnblogs.com/hellxz/p/11402166.html](https://www.cnblogs.com/hellxz/p/11402166.html)

docker compose 笔记
===
1. 安装docker compose:
```
#先安装pip
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
sudo python get-pip.py    # 运行安装脚本
pip --version #验证pip安装情况
sudo pip install -U docker-compose # 安装docker-compose
sudo docker-compose version #验证安装情况
```

2. 运行docker compose
首先编辑好docker-compose.yml文件.然后再docker-compose.yml文件所在目录执行一下命令:
```
sudo docker-compose up -d
```

3. 停止docker compose
```
sudo docker-compose down
```