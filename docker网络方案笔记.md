## [Home](Home) >> [Docker相关笔记](Home) >> docker 网络方案笔记
docker网络方案中overlay方案是专门为跨主机问题二设计的。
overlay 网络方案中又包括两种方案：swarm集群 和 libnetwork的Overlay网络。其中后者需要一个健值数据库；前者似乎无法与docker-compose相配合。

### 1.2.1 [swarm集群方案](swarm集群方案)

### 1.2.2 [libnetwork的Overlay网络方案](libnetwork的Overlay网络方案)