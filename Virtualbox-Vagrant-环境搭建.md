## Virtualbox+Vagrant 环境搭建

### 常用命令：

查看现有镜像：
```
$ vagrant box list
```
安装镜像：
```
$ vagrant box add [镜像名] [镜像文件路径]
```
启动镜像：
```
$ vagrant up
```
远程登录（需另开一个命令窗口）：
```
$ vagrant ssh
```

### 网络设置

&nbsp;&nbsp;&nbsp;&nbsp;
将网卡改成桥接模式。这样既可以宿主机和虚拟机互访，也可以各个虚拟机之间联通。如果虚拟既无法访问宿主机，检查一下防火墙规则设置。

### 挂载共享目录
&nbsp;&nbsp;&nbsp;&nbsp;
命令如下：
```
mount -t vboxsf share /home/miss/share
```