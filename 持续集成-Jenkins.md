经过上述流程，终于到了Jenkins实际执行的流程。CI环境中使用的是Master/Salve架构，同一个Master同时控制多个Slave节点进行工作。
每个Jenkins任务都需要配置Jenkins的config.xml文件实现。而在任务数量达到一定级别后，手工去配置每个任务会变得非常复杂。因此引入了Jenkins Job Builder (JJB)这个Python工具。JJB通过解析用户配置的YAML文件来自动生成config.xml。而YAML文件使用比较易读的语法，支持弹性的模板系统，且支持版本控制便于不断修改。这些特性使得配置大量Jenkins任务变得容易。
Zuul并不去指定具体Jenkins任务是什么，而是只指定对一个项目的一个pipeline需要去执行哪些Jenkins任务。具体指定每个Jenkins任务的内容是由JJB来做的。
在Jenkins的任务中，完成对代码的check out、build，然后进行按照定义进行实际的测试。
在OpenStack的实践中，Jenkins使用Zuul和Gearman进行管理。 Jenkins中的Job类型包括：
Gate tests
•	unit tests
•	integraton tests
•	code style
Post-merge automation
•	docs
•	tarballs
•	pypi
Jobs under development
•	experimental
•	silent
•	non-voting
Periodic jobs
•	bitrot checks
•	image updates
•	very long tests
作用：消息系统，分发来自Zuul的工作，Gearman将job server的job发送到job workers上。 流程：
1.	Worker注册到Gearman中
2.	Zuul提交构建请求到Gearman
3.	Gearman分发Job到Workers
