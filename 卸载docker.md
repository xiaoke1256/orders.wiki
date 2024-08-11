查看有没有安装过旧版
```
yum list installed | grep docker
```
停止docker
```
systemctl stop docker
```
删除安装过docker的相关包
```
yum -y remove containerd.io.x86_64 \ 
              docker-buildx-plugin.x86_64 \ 
              docker-ce.x86_64 \ 
              docker-ce-cli.x86_64 \ 
              docker-ce-rootless-extras.x86_64 \ 
              docker-compose-plugin.x86_64
```
删除相关的软件包：
```
yum remove -y docker*
```