Docker笔记
===

1. 开始即启动的命令：
```
sudo docker run -d -v /registry:/var/lib/registry -p 5000:5000 --restart=always --name registry registry:2
```