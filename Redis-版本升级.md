在centos7中安装redis发现是3.2版本。如果要安装最新版本，要进行以下操作：

现删除redis。
```
 sudo yum remove redis
```
```
sudo yum install epel-release
sudo yum install https://rpms.remirepo.net/enterprise/remi-release-7.rpm
sudo yum-config-manager --enable remi
```
然后执行安装操作：
```
sudo yum install redis
```