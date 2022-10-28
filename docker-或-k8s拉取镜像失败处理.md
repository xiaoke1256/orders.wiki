具体看[这里](https://blog.csdn.net/qq_45439217/article/details/123477846)

#### 现象
&nbsp;&nbsp;&nbsp;&nbsp;`kubectl  describe po pod-name -n namespace`查看报错信息。发现是 gcr.io/google_containers/kubedns-amd64:1.8 镜像无法拉取。  
```
ImagePullBackOff
```

#### 解决方案
&nbsp;&nbsp;&nbsp;&nbsp;`docker search kubedns-amd64:1.8`去看哪些网站可以拉取这些镜像。然后可以发现`dingzh/kubedns-amd64-1.8`这个镜像。

执行以下命令拉取
```
docker pull dingzh/kubedns-amd64-1.8
```


