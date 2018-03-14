# All Rights Reserved.
#
#    Licensed under the Apache License, Version 2.0 (the "License"); you may
#    not use this file except in compliance with the License. You may obtain
#    a copy of the License at
#
#         http://www.apache.org/licenses/LICENSE-2.0
#
#    Unless required by applicable law or agreed to in writing, software
#    distributed under the License is distributed on an "AS IS" BASIS, WITHOUT
#    WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the
#    License for the specific language governing permissions and limitations
#    under the License.

from basecommands import BaseCommands
from functools import partial
from phantasos.cli import cliutils


class PoolCommands(BaseCommands):
    """Set of commands that allow you to manage pool."""

    def __init__(self):
        super(PoolCommands, self).__init__()

    @cliutils.args("--pool-type", dest="pool_type", type=str,
                   required=True, help="The type of resources pool")
    def list(self, papi, pool_type):
        table_header = ("id", "status", "pxe_count",
                        "servers", "resource_type", "mode")

        data_keys = ["id", "status", "resource_type", "mode"]
        help_functions = [self._help_function]

        data_json = self._get_data_json(pool_type)
        mapping_dict = partial(self.mapping_data_to_dict,
                               data_keys=data_keys,
                               help_functions=help_functions)
        pool_list = map(mapping_dict, data_json)

        cliutils.print_list(pool_list, table_header)

    @cliutils.args("--resource-id", dest="resource_id", type=str,
                   required=True, help="The id of resource")
    @cliutils.args("--pool-type", dest="pool_type", type=str,
                   required=True, help="The type of resources pool")
    def show(self, papi, resource_id, pool_type):

        data_json = self._get_data_json(pool_type)
        data_values = self._make_resource_detail(data_json, resource_id)
        import pprint
        pprint.pprint(data_values)

    def mapping_data_to_dict(self, x, data_keys, help_functions):
        data_dict = {}
        for key in data_keys:
            data_dict[key] = x[key]

        for function in help_functions:
            function(x, data_dict)
        return data_dict

    def _help_function(self, data_json, data_dict):
        pxe_count = len(data_json['pxes'])
        data_dict['pxe_count'] = pxe_count

        server_dict = {}
        for i in range(pxe_count):
            dict_key = "az" + str(i + 1)
            server_dict[dict_key] = len(data_json['servers'][i])
        server_dict['router'] = len(data_json['servers'][pxe_count])

        data_dict['servers'] = server_dict

    def _make_resource_detail(self, data_json, resource_id):
        data = filter(lambda x: x['id'] == resource_id, data_json)[0]

        data_dict = {}
        self._get_resource_datails(data, data_dict)
        return data_dict

    # TODO: modify this function to adapt new data structure of json.

    def _get_resource_datails(self, data_json, data_dict):
        data_dict['id'] = data_json['id']
        data_dict['mode'] = data_json['mode']
        data_dict['status'] = data_json['status']
        data_dict['resource_type'] = data_json['resource_type']

        pxes_list = [{'ip': filter(lambda data: data != '--', x['ip'].split("|")),
                      'name': x['name']} for x in data_json['pxes']]
        data_dict['pxe_list'] = pxes_list

        servers_list = []
        for i in range(len(pxes_list)):
            servers_list.extend([{'ip': filter(lambda data: data != '--', x['ip'].split("|")),
                                  'name': x['name'], 'server_id': x['server_id']}
                                 for x in data_json['servers'][i]])
        data_dict['server'] = servers_list

        data_dict['router'] = [{'ip': filter(lambda data: data != '--', x['ip'].split("|")),
                                'name': x['name']} for x in data_json['servers'][len(pxes_list)]]
