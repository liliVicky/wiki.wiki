主体架构
======

资源池文件设计（临时解决方案，后期考虑切sqlAlchemy）
-------------------------------------------

资源池中有多种资源类型的vm，有nfv、public及普通的编译器等。json的设计模板如下所示::


        {
            [{
            "id": "uuid"
            "mode": "nfv/public/compile"
            "pxes": ["pxe1", "pxe2", "pxe3"]
            "net":["net1", "net2", "net3"]
            "status": "available/used"},
            {
            "id": "uuid"
            "mode": "nfv/public/compile"
            "pxes": ["pxe1", "pxe2", "pxe3"]
            "status": "available/used"
            },
            ...]
        }

资源池类设计
----------

资源池类主要是对资源池的管理，主要是资源文件的管理::
class Pool:

    def __init__(self, pool_file, pool_db):
        if pool_file:
            with open(pool_file) as fd:
                self.resources = json.loads(fd)
        ...

    def get_all(self):
        """得到资源的所有信息."""

        pass

    def delete(self, id):
        """删除具体的资源组."""

        pass

    def refresh(self):
        """对资源池进行刷新.

        eg: 资源的梳理的维护
        """
        pass

    def get_subpools(self):
        """得到所有池的信息."""

        pass

ARKPool(Pool):

    def get_bare_resource(self, mode):
        """获得一套组好网的'裸机'资源.

        param mode: 组网模式 nfv, public, compiler
        """

        pass

    def install(self, mode):
        """对已组好网的资源进行安装

        param mode: 组网模式 nfv, public, compiler
        """

        pass


执行引擎ExecEngine
----------------

安装执行引擎通过ssh登录到环境上对'裸机'资源进行FSO-Install安装::
class ExecEngine(object):

    def __init__(self, bare_resources, mode):
        self.bare_resources = bare_resources

    def run(self):
        """执行FSO安装'裸机'资源."""

        pass

    def _sub_run(self):
        """若是public模式下，则需要进行多az的安装"""

    def _config(self):
        """若是public模式下，则需要对级联和被级联进行对接操作"""


class ResultConsumer(object):

    def __init__(self, bare_resources):
        self.bare_resources = bare_resources

    def __enter__(self):
        """暂时没想到是否有用"""

    def __exit__(self, bare_resources):
        """execEngine.run后退出上下文后，ResultConsumer
        需要对'逻辑'资源上的日志进行收集."""

        pass

示例代码如下所示::

with ResultConsumer(bare_resources):
    execEngine(bare_resources, 'public').run()

守护进程
-------

守护进程对'资源池'进行维护操作::

class GuardProcess(multiprocessing):

    def __init__(self, pool):
        """守护进程的初始化.

        param pool: 一个pool实例化对象
        """
        self.pool = pool
    def run(self):
        """启动进程对资源池进行监护.
        """
        while true:
            self.pool.refresh()
        ...
