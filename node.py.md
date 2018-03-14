class Node(object):
    def __init__(self, name, ip, creator, username, password):
        self.name = name
        self.ip = ip
        self.creator = creator
        self.username = username
        self.password = password


class ARKTep(Node):
    def __init__(self, name, ip, creator, username, password):
        super(ARKTep, self).__init__(name, ip, creator, username, password)

    def _install_env(self):
        pass


class ARKServer(Node):
    def __init__(self, name, ip, creator, username, password, server_id):
        super(ARKServer, self).__init__(name, ip, creator, username, password)
        self.server_id = server_id

    def _setting_config(self):
        pass