https://zuul-ci.org/docs/zuul/admin/components.html
https://zuul-ci.org/docs/nodepool/configuration.html#kubernetes-driver
https://zuul-ci.org/docs/zuul/developer/specs/container-build-resources.html

Zuul调度程序通过ZooKeeper协议与Nodepool通信。
Nodepool需要外部ZooKeeper集群，Zuul调度程序需要能够在TCP端口2181上连接到该集群中的主机。

Nodepool启动程序和Zuul执行程序都需要能够与nodepool提供的主机通信。
如果这些是在专用网络上，则Executors需要能够将流量路由到它们。


https://github.com/Huxpro/huxpro.github.io

https://shihai1991.github.io/