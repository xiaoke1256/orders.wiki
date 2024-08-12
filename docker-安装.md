设置源
```
yum-config-manager --add-repo http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo
```
如果yum-config-manager 没有则先安装 yum-utils
```
yum install -y yum-utils
```

查看支持的版本
```
yum list docker-ce --showduplicates | sort -r
```
安装指定的版本
```
yum -y install docker-ce-20.10.17-3.el7
```
查看是否安装成功
```
yum list installed | grep docker
```
docker 开机即启动
```
systemctl enable docker
```
docker操作指令
```
systemctl start docker
systemctl stop docker
systemctl status docker
```