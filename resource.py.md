import node


class Resource(object):
    def __init__(self, env_id, env_info, mode, resource_type, status):
        """
        
        :param env_id: env id
        :param mode: NFV/PUB
        :param resource_type: bare/install
        :param status: creating/available/using/used
        """
        self.env_id = env_id
        self.env_info = env_info
        self.mode = mode
        self.resource_type = resource_type
        self.status = status


class ARKResource(Resource):
    def __init__(self, env_id, env_info, mode, resource_type, status):
        super(ARKResource, self).__init__(env_id, env_info,
                                          mode, resource_type, status)
        self.pxes = []
        self.servers = []

    def mapping_ark_tep(self, env_info):
        env_ip = env_info['server_ip'].split('|')[0]
        tep = node.ARKTep(env_info['alias'], env_ip, env_info['creator'],
                          env_info['username'], env_info['password'])
        return tep

    def mapping_ark_server(self, env_info):
        server = node.ARKServer(env_info['alias'], env_info['server_ip'],
                                env_info['creator'], env_info['username'],
                                env_info['password'], env_info['assert_number'])
        return server

    def generate_pub_resource_list(self, ark_resource):
        env_info = ark_resource.env_info
        tep_list = [env for env in env_info["result"] if "tep" in env["alias"]]

        server_list = [env for env in env_info["result"]
                       if "tep" not in env["alias"]]

        tep_map_list = map(self.mapping_ark_tep, tep_list)
        server_map_list = map(self.mapping_ark_server, server_list)

        for i in range(len(tep_map_list)):
            az_name = "az" + str(i)
            az_server = []
            for tep in tep_map_list:
                if az_name in tep.name:
                    ark_resource.pxes.append(tep)
            for server in server_map_list:
                if az_name in server.name:
                    az_server.append(server)
                ark_resource.servers.append(az_server)
        return ark_resource

    def generate_nfv_resource_list(self, ark_resource):
        env_info = ark_resource.env_info

        tep_list = [env for env in env_info["result"] if "tep" in env["alias"]]
        server_list = [env for env in env_info["result"] if "fsp" in env["alias"]]

        tep_map_list = map(self.mapping_ark_tep, tep_list)
        server_map_list = map(self.mapping_ark_server, server_list)

        ark_resource.pxes = tep_map_list
        ark_resource.servers = server_map_list

        return ark_resource