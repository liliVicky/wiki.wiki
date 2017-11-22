o	(1a)贡献者提交新patch（主要执行Check测试），
或者
o	(1b)核心团队成员Approve一个patch（主要执行Gate测试），
之后，
o	(2)Geriit提交一个通知事件到它的事件流中（event stream），
o	(3)Zuul从Gerrit的事件流中读取事件，
o	(4)然后匹配事件到一个或多个pipeline，
o	(5)Zuul针对patch对应的项目执行pipeline（调用Jenkins执行Jenkins jobs），
o	(6)Jenkins被调用来执行具体任务（编译、执行等），并返回结果到Jenkins的事件流中，
o	(7)Zuul从Jenkins的事件流中读取事件，
o	(8)根据结果，Zuul在Gerrit中对patch添加一个review结果
