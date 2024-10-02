1. 日志配置

修改 /etc/sysconfig/keepalived 文件如下：
```
KEEPALIVED_OPTIONS="-D -S 6"
```
修改 /etc/rsyslog.conf 文件，在 `# Save boot messages also to boot.log`下增加以下部分：
```
local6.*                            /var/log/keepalived.log
```