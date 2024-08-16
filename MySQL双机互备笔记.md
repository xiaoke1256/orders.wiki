## 1. 创建网络

## 2. 启动Mysql

在两台机器上创建以下目录：`/usr/local/dockercontainer/mysql/conf/`和 `/usr/local/dockercontainer/mysql/data`。`/usr/local/dockercontainer/mysql/conf/`目录下创建文件 "my.cnf" ,内容如下：
```
# Copyright (c) 2017, Oracle and/or its affiliates. All rights reserved.
#
# This program is free software; you can redistribute it and/or modify
# it under the terms of the GNU General Public License as published by
# the Free Software Foundation; version 2 of the License.
#
# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
# GNU General Public License for more details.
#
# You should have received a copy of the GNU General Public License
# along with this program; if not, write to the Free Software
# Foundation, Inc., 51 Franklin St, Fifth Floor, Boston, MA 02110-1301 USA
#
# The MySQL Server configuration file.
#
# For explanations see
# http://dev.mysql.com/doc/mysql/en/server-system-variables.html
[mysqld]
log-bin=mysql-bin
server-id=1
pid-file = /var/run/mysqld/mysqld.pid
socket = /var/run/mysqld/mysqld.sock
datadir = /var/lib/mysql
secure-file-priv= NULL
# Disabling symbolic-links is recommended to prevent assorted security risks
symbolic-links=0
# Custom config should go here
!includedir /etc/mysql/conf.d/
max_connections=1000
wait_timeout=120
interactive_timeout=300
lower_case_table_names=1
slave_sql_verify_checksum=0
max_allowed_packet=1073741824
```

其中"server-id"需要修改，集群中不能有相同的"server-id"。 

启动MySql命令如下。注意启动时指定网络和ip。
机器1上执行：
```
docker run --restart=unless-stopped -d  --network my-overlay --ip 192.168.1.11 --name mysql -p 3306:3306 -v /usr/local/dockercontainer/mysql/conf/my.cnf:/etc/mysql/my.cnf -v /usr/local/dockercontainer/mysql/data:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=root mysql:8.0.27
```
机器2上执行：
```
docker run --restart=unless-stopped -d  --network my-overlay --ip 192.168.1.12 --name mysql -p 3306:3306 -v /usr/local/dockercontainer/mysql/conf/my.cnf:/etc/mysql/my.cnf -v /usr/local/dockercontainer/mysql/data:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=root mysql:8.0.27
```

## 3. 设置Master

## 4. 设置Slave
