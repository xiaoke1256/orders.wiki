1. 日志配置

修改 /etc/sysconfig/keepalived 文件如下：
```
KEEPALIVED_OPTIONS="-D -S 6"
```
修改 /etc/rsyslog.conf 文件，在 `# Save boot messages also to boot.log`下增加以下部分：
```
local6.*                            /var/log/keepalived.log
```
重启 rsyslog 和 keepalived
```
# systemctl restart keepalived
# systemctl restart rsyslog
```
然后就可以在 /var/log/keepalived.log 文件中查看日志了。

2. 脚本无权限执行

可以参考[这里](https://zhuanlan.zhihu.com/p/650304556)。