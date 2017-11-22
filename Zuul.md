Zuul是面向流水线的项目主干门禁与自动化系统。和Gerrit与Jenkins有接口，配置灵活（layout.yaml），适合多种项目的自动化，可以并行执行一系列变更的测试。 Zuul通过Gerrit事件，找到对应的pipeline进行后续处理。而pipeline中定义了需要执行哪些Jenkins任务。这些都是在Zuul的配置文件layout.yaml中定义的。而对于每个项目的每个pipeline，需要执行哪些任务，在此配置文件中project一节定义。
引入Zuul而不是直接使用Gerrit触发Jenkins的原因是，Jenkins每次只能执行一个任务。这种线性执行是因为考虑到复杂的依赖关系，但是这在需要测试的修改数量增加时就会验证影响效率：如果一个测试需要执行1小时，每天只能执行24次测试，只能对24个修改做出验证。通过引入Zuul使Jenkins并发测试成为可能。
Zuul同时还可以很好的处理具有复杂依赖关系的多个patch。它能监控正在执行的任务，并可提前结束掉因依赖的patch测试失败而必定失败的测试任务。
Zuul的两个主要组件：scheduler和merger。Zuul保证合并进入源代码库的变更都是通过测试的。
OpenStack的Zuul Pipelines类型包括：check、gate、release、silent、experimental、periodic... Zuul会监测Gerrit的事件以触发相应的Pipeline及其对应的Job。
Zuul是一个python守护进程，作为Gerrit和Jenkins之间的gateway。 它使用Jenkins Gearman插件监听由Jenkins注册的Gerrit流事件提要和触发作业功能。 作业触发规范是用YAML编写的，并以/zuul/layout.yaml的形式存放在git repository integration / config.git中。
架构概述
下面描述的Settings大部分来自于/etc/zuul/zuul.conf，这个文件在puppet中被维护。
Zuul与Gerrit master保持ssh连接，它作为jenkins-bot用户连接并发出Gerrit命令行事件流， 它提供了一个可以由jenkins-bot用户看到的发生在Gerrit中的任何事情的json feed。
主要流程是Zuul-server，在启动时，它会启动一个用于与Jenkins进行通信的嵌入式Gearman服务器。另一个独立的过程是zuul-merger，它连接到zuul-server，并处理在目标分支末端上提出的patches的git合并。
Zuul git 仓库
每当检测到一个新项目时，Zuul将在guit.rm中定义的基本路径下从Gerrit主机中克隆一个非裸存储库。 Zuul使用非裸存储库来将接收到的修补程序与针对其分支的尖端进行合并。
最终结果通常是在refs / zuul / <branch> / Z ...下被标记为git引用的合并提交。 引用在触发作业时传递，因此Jenkins可以最终抓取它。
本地合并提交公共和在Gerrit上是不可用。 尽管如此，Zuul裸机库可通过端口9418上的git协议提供给Wikimedia内部网络。这可以通过使用/ etc / default / git-daemon配置的git-daemon来实现。 守护进程仅限于使用puppet中定义的规则的内部网络。
通过slave连接到Zuul仓库
应该使用主机名zuul.eqiad.wmnet访问Zuul存储库，该主机名指托管Zuul的服务器（截至2014年1月：gallium.wikimedia.org）。
在服务器上，可以使用以下方式克隆mediawiki / core存储库：git clone git：//zuul.eqiad.wmnet：9418 / mediawiki / core /虽然主分支不会是gerrit而是随机补丁合并。
截至2014年7月，正在进行的一项工作是使Zuul合并在第二台服务器lanthanum.eqiad.wmnet上运行。 流程概述是：
Git replications
注意持续集成产品服务器还会在/srv/ssd/gerrit下接收Git存储库，那些是不适合通过Zuul测试patch集的裸仓库，副本会被配置用于两个主要的用途：
1、	通过Gerrit2.8不支持的git存档获取快照
2、	将它们用作参考存储库，以避免Jenkins Slaves通过网络获取整个存储库。Git clone 将创建硬链接，因为这些仓库和工作区位于同一个 ssd 上
Triggering
收到事件后，Zuul将通过YAML文件中定义的工作流规范（integration/ config.git中提供）传递。Zuul将与其内部的Gearman守护进程通信，启动Gearman功能并恢复执行。Gearman服务器从Zuul接收一组参数，如项目名称和提交SHA1，然后找到合适的worker执行该功能。Jenkins运行这个job并执行Gearman function，报告由Jenkins worker处理的测试结果，以更新job描述，并由Zuul本身在Gerrit上评论回复。
每当Jenkins无法使用或在运行时删除作业时，构建结果将被视为丢失，Zuul会将构建的状态报告为LOST。
分离check和test
在patch upload上执行的jobs被从运行在check pipeline中的上传的patch中执行代码分离，这些jobs是不在check和test pipeline中的。这是因为未知的注册帐号无法在Jenkins slaves上执行代码。 （一旦运行在Continuous_integration / Architecture / Isolation中，这将不再需要。）
Test pipeline白名单和check pipeline否定白名单应该保持同步。

