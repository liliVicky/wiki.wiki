
import fcntl
import json
import os

from ConfigParser import ConfigParser
from phantasos.cli import commands

BASE_PATH = "/etc/phantasos"
CONFIG_PATH = "phantasos.conf"

_FUNCTION_MAP = {"ARKPool": commands.ARKPool,
                "PhysicalPool": commands.PhysicalPool}


class BaseCommands(object):
    def __init__(self):
        _config_path = os.path.join(BASE_PATH, CONFIG_PATH)
        self.config = self._load_config(_config_path)

    def _load_config(self, config_path):
        config = ConfigParser()
        config.read(config_path)
        return config

    def _get_data_json(self, pool_type):
        data_file = self.config.get(pool_type, "data_file")

        with open(data_file, 'r') as f:
            fcntl.flock(f.fileno(), fcntl.LOCK_EX)
            data_json = json.load(f)

        return data_json

    def _get_class(self, call_function):
        return _FUNCTION_MAP[call_function]

    @classmethod
    def get_class(self, call_function):
        return _FUNCTION_MAP[call_function]

    def _get_object_from_class(self, pool_type,):
        pool_file = self.config.get(pool_type, "data_file")
        function_name = self.config.get(pool_type, "call_function")

        pool_class = self._get_class(function_name)

        pool = pool_class(pool_file, pool_type)
        return pool
