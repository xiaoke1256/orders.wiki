### ifconfig命令没装怎么办？

```
$ sudo yum install ifconfig
```
还是没找到？
```
$ sudo yum search ifconfig
```
或
```
$ sudo yum search all ifconfig
```
然后
```
$ sudo yum install net-tools
```