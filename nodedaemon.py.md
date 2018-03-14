
import phantasos.common.log as log
import os
import sys

from ConfigParser import ConfigParser
from daemon import Daemon
from phantasos.cli.commands.basecommands import BaseCommands
from phantasos.module.resource_pool import ResourcePool


BASE_PATH = "/etc/phantasos"
CONFIG_PATH = "phantasos.conf"


class NodeDaemon(Daemon):

    def __init__(self, pidfile):
        super(NodeDaemon, self).__init__(pidfile)
        self.pools = []
        self._stopped = False
        log.init("phantasos", file_path="/var/log/phantasos/phantasos.log")

    def run(self):
        log.info("starting to refresh resource_pool")
        resource_pool = ResourcePool()

        while not self._stopped:
            resource_pool.refresh()

    def set_pools(self, pool):
        if pool not in self.pools:
            self.pools.append(pool)

    def set_stop(self, is_stop):
        self._stopped = is_stop

    def _load_pools_from_config(self):
        _config_path = os.path.join(BASE_PATH, CONFIG_PATH)
        self.config = self._load_config(_config_path)
        pool_list = self.config.get('DEFAULT', 'pool_list').split(',')

        log.info("starting to load pools info")

        for section in pool_list:

            log.info("loading, %s" % section)

            pool_file = self.config.get(section, "data_file")
            call_function = self.config.get(section, "call_function")

            pool_class = BaseCommands.get_class(call_function)
            pool = pool_class(pool_file, section)
            self.set_pools(pool)

            log.info("loaded, %s" % section)

    def _load_config(self, config_path):
        config = ConfigParser()
        config.read(config_path)
        return config


def main():
    daemon = NodeDaemon('/var/tmp/nodedaemon.pid')
    if len(sys.argv) < 2:
        daemon.run()
    else:
        if sys.argv[1] == 'start':
            daemon.start()
        elif sys.argv[1] == 'stop':
            daemon.stop()

if __name__ == '__main__':
    sys.exit(main())
