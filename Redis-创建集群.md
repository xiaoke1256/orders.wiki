### 1. 分片模式

每个节点，先修改配置文件：
```
port 6379
# 开启集群功能
cluster-enabled yes
# 节点心跳失败的超时时间
cluster-node-timeout 5000
# 绑定地址
bind 0.0.0.0
# 让redis后台运行
daemonize yes
# 注册的实例ip
replica-announce-ip 192.168.249.136
# 保护模式
protected-mode no
# 数据库数量
databases 16
```
执行创建集群命令：
```
redis-cli --cluster create --cluster-replicas 1 192.168.249.136:6379 192.168.249.137:6379 192.168.249.138:6379 192.168.249.139:6379 192.168.249.140:6379 192.168.249.141:6379
```

### 1. 主备模式

先把主从模式的redis实例安装好，再安装sentinel 集群.

要启动sentinel 需执行以下命令：
```
setenforce 0
```
或者编辑 /etc/selinux/config 文件，将 `SELINUX=enforcing` 改成 `SELINUX=disabled`.

sentinel.conf 配置文件：
```
daemonize yes
protected-mode no
sentinel monitor mymaster 192.168.249.136 6379 2
```
如果发现配置文件中有myid配置请删除改行。