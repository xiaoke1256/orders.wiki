Docker笔记
===
1. 修改docker配置：

在/etc/docker/目录下创建文件daemon.json，内容如下：
```
{
  "registry-mirrors": ["https://docker.mirrors.ustc.edu.cn/"],
  "insecure-registries": ["192.168.66.100:5000"]
}
```
2. 开始即启动的命令：
```
sudo docker run -d -v /registry:/var/lib/registry -p 5000:5000 --restart=always --name registry registry:2
```