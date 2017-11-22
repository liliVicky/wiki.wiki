OpenStack采用Gerrit进行代码审查，主要的配置内容包括：project、group、users、acl（访问控制列表）。与Gerrit集成主要通过hooks、event-stream、REST API。
States of a Patch
1.	Code Submitted
2.	Code Verified
3.	Code Reviewed
4.	Code Accepted
5.	Code Merged
Gerrit Triggers类型
1.	Patchset uploaded
2.	Change merged
3.	Comment added (review state)
4.	Ref updated (branches, tags, etc)
Gerrit与Jenkins集成
在Gerrit评论中显示Jenkins的Job执行结果和耗时，作为审查的依据
