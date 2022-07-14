
1. sudo kubeadm init 命令时发现 /proc/sys/net/bridge/bridge-nf-call-iptables contents are not set to 1

具体提示信息如下：
```
[ERROR FileContent--proc-sys-net-bridge-bridge-nf-call-iptables]: /proc/sys/net/bridge/bridge-nf-call-iptables contents are not set to 1 
```

先赋予`/etc/sysctl.conf`文件写权限，然后执行以下命令：
```
$ echo "net.bridge.bridge-nf-call-iptables=1" >> /etc/sysctl.conf
$ echo "net.bridge.bridge-nf-call-ip6tables=1" >> /etc/sysctl.conf
 
$ sysctl -p /etc/sysctl.conf
```