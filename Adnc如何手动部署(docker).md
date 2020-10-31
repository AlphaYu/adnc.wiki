![](https://discourse-cloud-file-uploads.s3.dualstack.us-west-2.amazonaws.com/github/original/2X/c/c0e0f8a6eae69b57a7465cdc578fc63874783f8d.png)
现在是容器的时代，不管是不是开发微服务都建议大家使用docker部署。<br/>
linux+dokcer是最好的搭配，如果您只安装了windows，可以考虑安装linux虚拟机。<br/>
adnc部署到服务器，需要先安装mysql、redis、rabbitmq、mongogdb、skywalking、consul、nginx。<br/>
安装mysql、redis、rabbitmq、mongogdb请参考[如何快速跑起来](https://github.com/AlphaYu/Adnc/wiki/%E5%A6%82%E4%BD%95%E5%BF%AB%E9%80%9F%E8%B7%91%E8%B5%B7%E6%9D%A5)，里面有详细介绍。<br/>
下面介绍如何安装consul,skywalking,nginx<br/>
## 安装consul
consul是微服务的中转中心(注册中心/配置中心)，最重要的组件。如果consul服务器挂了，系统也回奔溃。因为重要，所有我们必须要部署一个集群<br/>
consul 原来图。
直接在linux环境部署consul集群，配置很麻烦，使用docker虽简单了很多，但操作步骤还是很多的。
1. 拉取cosnul镜像文件
```
docker pull consul
```
2. 部署服务端节点server1
> -d 后台运行<br/>
> -p 8510:8500 主机8510端口映射到容器8500端口。这样，主机IP:8510就可以访问容器了。<br/>
> -v 挂载文件，-v 参数可以出现多次，我们分别将data数据与config存放在主机。<br/>
> --name=consul_server_1 容器的名称，这里不要用重复的名称，要有一点规则。<br/>
> -server 表示服务节点<br/>
> -bootstrap-expect=3：表示期望提供的SERVER节点数目，数目一达到，它就会被激活，然后就是LEADER了。我们设定是3个服务节点，部署consul集成server节点至少3个。<br/>
> -ui 开启ui界面，部署成功后我们可以通过`http://你的主机Ip:8510`，访问这个节点的ui界面。<br/>
> -node=consul_server_1 节点名字，最好和容器名称一样，方便运维。 <br/>
> -datacenter=adnc_dc 集群数据中心名称<br/>
```
docker run -d -p 8510:8500 --restart=always -v /root/data/consul/server1/data:/consul/data -v /root/data/consul/server1/config/:/consul/config -e CONSUL_BIND_INTERFACE='eth0' --privileged=true --name=consul_server_1 consul agent -server -bootstrap-expect=3 -ui -node=consul_server_1 -client='0.0.0.0' -data-dir /consul/data -config-dir /consul/config -datacenter=adnc_dc;　
```
3. 为了让Consul实例2加入集群，首先获取一下Consul节点1的IP地址。
```
JOIN_IP="$(docker inspect -f '{{.NetworkSettings.IPAddress}}' consul_server_1)";
```
4. 部署服务端节点server2
> -join=$JOIN_IP $JOIN_IP 上面获取的server1节点的ip,join表示加入集群。<br/>
> -name=consul_server_2<br/>
> -node=consul_server_2<br/>
> -datacenter=adnc_dc<br/>
```
docker run -d -p 8520:8500 --restart=always -v /root/data/consul/server2/data:/consul/data -v /root/data/consul/server2/config/:/consul/config -e CONSUL_BIND_INTERFACE='eth0' --privileged=true --name=consul_server_2 consul agent -server -ui -node=consul_server_2 -client='0.0.0.0' -datacenter=adnc_dc -data-dir /consul/data -config-dir /consul/config -join=$JOIN_IP;　
``` 
5. 部署服务端节点server3
> -join=$JOIN_IP $JOIN_IP 上面获取的server1节点的ip,join表示加入集群。<br/>
> -name=consul_server_3<br/>
> -node=consul_server_3<br/>
> -datacenter=adnc_dc<br/>
```
docker run -d -p 8530:8500 --restart=always -v /root/data/consul/server3/data:/consul/data -v /root/data/consul/server3/config/:/consul/config -e CONSUL_BIND_INTERFACE='eth0' --privileged=true --name=consul_server_3 consul agent -server -ui -node=consul_server_3 -client='0.0.0.0' -datacenter=adnc_dc -data-dir /consul/data -config-dir /consul/config -join=$JOIN_IP;
```
6. 验证服务端节点是否加入集群
```
docker exec consul_server_1 consul operator raft list-peers
```
显示信息如下，表示集群搭建成功，consul_server_1是leader。
```
[root@VM-0-4-centos ~]# docker exec consul_server_1 consul operator raft list-peers
Node             ID                                    Address          State     Voter  RaftProtocol
consul_server_1  0026bb2d-d2e8-5681-a3ad-ada57036e2e1  172.17.0.2:8300  leader    true   3
consul_server_2  fc655a2d-556b-f6aa-1b17-d189da0081b4  172.17.0.3:8300  follower  true   3
consul_server_3  3cc9fc4e-a65c-1666-ab4c-d6cb5cfefd8a  172.17.0.4:8300  follower  true   3
```
7. 部署client节点并且加入集群，client节点可以N多个，一般来说每台服务器都需要部署一个client节点。
> -join=$JOIN_IP $JOIN_IP 上面获取的server1节点的ip,join表示加入集群。<br/>
> -name=consul_client_1<br/>
> -node=consul_client_1<br/>
> -datacenter=adnc_dc<br/>
```
docker run -d -p 8550:8500 --restart=always -v /data/consul/client1/config:/consul/config -e CONSUL_BIND_INTERFACE='eth0' --name=consul_client_1 consul agent -node=consul_client_1 -join=$JOIN_IP -client='0.0.0.0' -datacenter=adnc_dc -config-dir /consul/config
```
> consul安装完成，我们在浏览器输入`http://你的主机IP:8510/ui/adnc_dc/nodes`,应该可以看到4个节点。
***

