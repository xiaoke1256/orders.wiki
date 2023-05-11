进入容器命令：

 kubectl exec -it nginx-56b8c64cb4-t97vb -- /bin/sh  （试着用 /bin/bash 代替）

或

kubectl exec -it my-pod --container main-app -- /bin/sh

拷贝文件命令：

kubectl cp -n 分区名 -c 容器名 pod名:文件绝对路径 文件目标位置

如：


kubectl cp -n zeus -c mysql zeus-mysql-back-0:data/test.sql ./test.sql