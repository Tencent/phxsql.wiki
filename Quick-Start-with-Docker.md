## Table of Contents

* [Quick Start a Simulate Cluster on One Machine](#quick-start-a-simulate-cluster-on-one-machine)
* [Deploy Cluster in Real World with Docker](#deploy-cluster-in-real-world-with-docker)

## Quick Start a Simulate Cluster on One Machine

With docker, you can quick test PhxSQL with a simulate cluster, as [test-with-docker.sh](https://github.com/tencent-wechat/phxsql/blob/master/test-with-docker.sh) do.

First install docker on your system ([documents](https://docs.docker.com/)). Then download PhxSQL image with:

```shell
docker pull phxsql/phxsql:latest
```

Create 3 containers as a PhxSQL cluster:

```bash
docker run -d --name node1 phxsql/phxsql:latest
docker run -d --name node2 phxsql/phxsql:latest
docker run -d --name node3 phxsql/phxsql:latest
```

> This will create a new docker volume inside container at `/data`, use `docker rm -v` when you want to remove the container so that the volume will be clean up.

Inspect their IP addresses:

```bash
ip1=$(docker inspect -f "{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}" node1)
ip2=$(docker inspect -f "{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}" node2)
ip3=$(docker inspect -f "{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}" node3)
```

Then you should wait for processes booting in each containers. Display processes of a container with:

```shell
docker top node1 # and node2, node3
```

Wait for `phxbinlogsvr`, `phxsqlproxy` and `mysqld`. Once PhxSQL finish booting, `docker top` should display like:

```
UID     PID     PPID    C    STIME    TTY    TIME        CMD
root    5888    5871    0    02:49    ?      00:00:00    tail -f /dev/null
root    6065    5888    0    02:49    ?      00:00:00    sh /phxsql/bin/mysqld_safe --defaults-file=/phxsql/etc/my.cnf --super_read_only
root    6067    5888    1    02:49    ?      00:00:00    /phxsql/sbin/phxbinlogsvr_phxrpc
root    6077    5888    4    02:49    ?      00:00:03    /phxsql/sbin/phxsqlproxy_phxrpc /phxsql/etc/phxsqlproxy.conf daemon
root    6079    5888    4    02:49    ?      00:00:03    /phxsql/sbin/phxsqlproxy_phxrpc /phxsql/etc/phxsqlproxy.conf daemon
999     7454    6065    0    02:49    ?      00:00:00    /phxsql/sbin/mysqld --defaults-file=/phxsql/etc/my.cnf --basedir=/phxsql/percona.src --datadir=/data/percona.workspace/data --plugin-dir=/phxsql/lib --user=mysql --super-read-only --log-error=/data/percona.workspace/log.err --pid-file=/data/percona.workspace/data/percona.pid --socket=/data/percona.workspace/tmp/percona.sock --port=11111
```

Then run `InitBinlogSvrMaster` command on any one of containers:

```shell
docker exec -it node1 phxbinlogsvr_tools_phxrpc \
    -f InitBinlogSvrMaster -h "$ip1,$ip2,$ip3" -p 17000
```

The cluster is active after the command finished and showed `add ip IP1 to master done`, `add ip IP2 to master done`, `add ip IP3 to master done`.

### Test the Cluster

Now you can play with the PhxSQL cluster through:

```shell
docker exec -it node1 mysql -u root -h $ip1 -P 54321
```

> Try replacing `node1` to `node2` or `node3`, `$ip1` to `$ip2` or `$ip3`, `54321` to `54322`, and run SQL command `select @@hostname, user();` to understand how PhxSQL fowarding the connections.

Try writing some data into cluster through the read/write port 54321:

```shell
docker exec -it node1 mysql -u root -h $ip1 -P 54321
mysql> create table ...
mysql> insert into ...
```

And then read from slaves through read only port 54322:

```shell
docker exec -it node1 mysql -u root -h $ip2 -P 54322 # and $ip3
mysql> select ...
```

Consistent data on each nodes should be observed.

## Deploy Cluster in Real World with Docker

You can use docker to quick deploy PhxSQL cluster of multiple machines.

It is recommended to read *[Quick Start a Simulate Cluster on One Machine](#quick-start-a-simulate-cluster-on-one-machine)* before your deployment, since lots of steps are similar.

Assume that your cluster consist of 3 machines which addresses are IP1, IP2 and IP3.

Run PhxSQL containers on **each machines**:

```shell
docker run -d --name phxnode --net host phxsql/phxsql:latest -i "your_inner_ip"
```

> This will create a new docker volume inside container at `/data`, use `docker rm -v` when you want to remove the container so that the volume will be clean up. In practice, it's better to use a [data volume container](https://docs.docker.com/engine/tutorials/dockervolumes/#/creating-and-mounting-a-data-volume-container) or a [named volume](https://docs.docker.com/engine/reference/commandline/volume_create/).

Wait for `phxbinlogsvr`, `phxsqlproxy` and `mysqld` started on each nodes. Display processes of a container with:

```shell
docker top phxnode
```

Once PhxSQL finish booting, `docker top` should display like:

```
UID     PID     PPID    C    STIME    TTY    TIME        CMD
root    5888    5871    0    02:49    ?      00:00:00    tail -f /dev/null
root    6065    5888    0    02:49    ?      00:00:00    sh /phxsql/bin/mysqld_safe --defaults-file=/phxsql/etc/my.cnf --super_read_only
root    6067    5888    1    02:49    ?      00:00:00    /phxsql/sbin/phxbinlogsvr_phxrpc
root    6077    5888    4    02:49    ?      00:00:03    /phxsql/sbin/phxsqlproxy_phxrpc /phxsql/etc/phxsqlproxy.conf daemon
root    6079    5888    4    02:49    ?      00:00:03    /phxsql/sbin/phxsqlproxy_phxrpc /phxsql/etc/phxsqlproxy.conf daemon
999     7454    6065    0    02:49    ?      00:00:00    /phxsql/sbin/mysqld --defaults-file=/phxsql/etc/my.cnf --basedir=/phxsql/percona.src --datadir=/data/percona.workspace/data --plugin-dir=/phxsql/lib --user=mysql --super-read-only --log-error=/data/percona.workspace/log.err --pid-file=/data/percona.workspace/data/percona.pid --socket=/data/percona.workspace/tmp/percona.sock --port=11111
```

After all processes started, run `InitBinlogSvrMaster` command on **one machine**:

```shell
docker exec -it phxnode phxbinlogsvr_tools_phxrpc \
    -f InitBinlogSvrMaster -h "IP1,IP2,IP3" -p 17000
```

The cluster is active after the command finished and showed `add ip IP1 to master done`, `add ip IP2 to master done`, `add ip IP3 to master done`.

Then you can test the cluster similarly as [above](#test-the-cluster)