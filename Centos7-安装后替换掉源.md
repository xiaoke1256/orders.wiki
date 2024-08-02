1. 从官网上下载新的源文件，地址如下：
http://mirrors.aliyun.com/repo/Centos-7.repo

2. 上传到 Centos服务器。

3. 备份 /etc/yum.repos.d/CentOS-Base.repo 文件
```
cd /etc/yum.repos.d/
mv CentOS-Base.repo CentOS-Base.repo.bak
```

4.将Centos-7.repo 拷贝到/etc/yum.repos.d/
```
mv ~/Centos-7.repo /etc/yum.repos.d/CentOS-Base.repo
```