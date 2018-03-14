import ctypes
import json
import spur
import time
import phantasos.common.log as log

from functools import partial
from itertools import groupby
from phantasos import constant
from phantasos.module import arkapi
from tephost import ConfigThread
from tephost import TempestThread
from tephost import InstallThread
from tephost import TepHostCli
from tephost import DownloadThread
from tephost import UploadLogThread as UploadLogThread_install
from tephost_upgrade import UploadLogThread as UploadLogThread_upgrade
from tephost_upgrade import UpgradeThread
from tephost_upgrade import RollbackThread
from tephost_upgrade import RevertSnapshotThread
from tephost_package import TepHostCliPackage


class Engine(object):
    """

    """
    def run(self, fsp_trunk_url, version, zuul_project, zuul_change_ids, job_name, zuul_branch, build_tag, zuul_changes, run_tempest, gate_record, to_rollback):
        pass

    def convert_to_server_info(self, server_list, fsp_trunk_url, version):
        server_info = {"stacks": {"stack_type": "", "vlan_config": "", "stack_name": "",
                                  "servers": [],
                                  "install": {"fsp_trunk_url": "", "version": ""}}}
        json_string = json.dumps(server_info)
        ori_server_info = json.loads(json_string)
        ori_server_info["stacks"]["install"]["fsp_trunk_url"] = fsp_trunk_url
        ori_server_info["stacks"]["install"]["version"] = version

        json_string = json.dumps(server_list)
        servers = json.loads(json_string)

        for server in servers:
            d = {"assert_number": "",
                 "password": "",
                 "server_ip": "",
                 "alias": "",
                 "bmc_addr": "",
                 "equipment_type": "",
                 "server_version": "",
                 "username": "",
                 "server_type": ""}
            d['alias'] = server["name"]
            d['assert_number'] = server["server_id"]
            ori_server_info["stacks"]["servers"].append(d)
        return ori_server_info

    def get_pxes_and_servers(slef, nodes):
        pxes = json.loads("[]")
        servers = json.loads("[]")
        for node in nodes:
            if node.type == 'pxe':
                d = {"ip": "", "username": "", "password": ""}
                d["ip"] = node.ip
                d["username"] = node.username
                d["password"] = node.password
                pxes.append(d)
        for i, k in groupby(nodes, lambda x: x.az):
            tmp = list(k)
            if len(tmp) != 1:
                server = json.loads("[]")
                for node in tmp:
                    if node.type == 'fsp':
                        d = {"name": "", "server_id": ""}
                        d["name"] = node.name
                        d["server_id"] = node.server_id
                        server.append(d)
                servers.append(server)
        return pxes, servers

    def terminate_thread(self, thread):
        """Terminates a python thread from another thread.

        :param thread: a threading.Thread instance
        """
        if not thread.isAlive():
            return

        exc = ctypes.py_object(SystemExit)
        res = ctypes.pythonapi.PyThreadState_SetAsyncExc(
            ctypes.c_long(thread.ident), exc)
        if res == 0:
            raise ValueError("nonexistent thread id")
        elif res > 1:
            # """if it returns a number greater than one, you're in trouble,
            # and you should call it again with exc=NULL to revert the effect"""
            ctypes.pythonapi.PyThreadState_SetAsyncExc(thread.ident, None)
            raise SystemError("PyThreadState_SetAsyncExc failed")


class ExecEngine(Engine):

    def __init__(self, pool_name, resource, mode):
        self.pool_name = pool_name
        self.resource = resource
        self.mode = mode
        pass

    def run(self, fsp_trunk_url, version, zuul_project, zuul_change_ids, job_name, zuul_branch, build_tag, zuul_changes, run_tempest, gate_record, to_rollback):
        pxes, servers = self.get_pxes_and_servers(self.resource.nodes)
        if self.mode == 'PUB':
            res = self._sub_run(pxes, zuul_project, zuul_change_ids, servers,
                                fsp_trunk_url, version, run_tempest, gate_record)
            return res
        elif self.mode == 'NFV':
            resource = pxes[0]

            tep_host = TepHostCli(resource['ip'], resource['username'],
                                  resource['password'])

            res = tep_host.nfv_deploy(
                self.convert_to_server_info(servers[0],
                                            fsp_trunk_url, version))
            return res
        else:
            pass

    def _sub_run(self, pxes, zuul_project, zuul_change_ids, servers, fsp_trunk_url, version, run_tempest, gate_record):
        version_time = time.strftime("%Y%m%d%H%M%S", time.localtime())
        log_path = 'http://10.177.113.88/gate-pubcloud-do-install/' + zuul_project + '/' + zuul_change_ids + '/' + version_time
        # log.info("log_path is : %s" % log_path)
        gate_record.log_path = log_path
        gate_record.save()
        # tool part
        try:
            arkapi.post_gerritinfo('', gate_record.env_id, gate_record.id, gate_record.jobname,
                                   gate_record.log_path, gate_record.patch, gate_record.project, '',
                                   gate_record.start_time, gate_record.type)
        except:
            pass

        download_threads = []
        install_threads = []
        config_threads = []
        tempest_threads = []
        upload_log_threads = []

        convert_info = partial(self.convert_to_server_info,
                               fsp_trunk_url=fsp_trunk_url,
                               version=version)

        for i in range(len(pxes)):
            download_thread = DownloadThread(self.pool_name, pxes[i], convert_info(servers[i]), "az" + str(i + 1))
            install_thread = InstallThread(self.pool_name, pxes[i], 'az' + str(i + 1))
            config_thread = ConfigThread(self.pool_name, pxes[i], "az" + str(i + 1))
            tempest_thread = TempestThread(self.pool_name, pxes[i], "az" + str(i + 1))
            upload_log_thread = UploadLogThread_install(self.pool_name, pxes[i], zuul_project, zuul_change_ids, "az" + str(i + 1), version_time)

            download_threads.append(download_thread)
            install_threads.append(install_thread)
            config_threads.append(config_thread)
            tempest_threads.append(tempest_thread)
            upload_log_threads.append(upload_log_thread)

        res = self._checkout_result(download_threads, "running download", constant.TimeoutConst.DOWNLOAD)
        if res == 0:
            res = self._checkout_result(install_threads, "running install", constant.TimeoutConst.INSTALL)
        if res == 0:
            res = self._checkout_result(config_threads, "running config", constant.TimeoutConst.CONFIG)
        if res == 0 and run_tempest == 'true':
            res = self._checkout_result(tempest_threads, "running tempest", constant.TimeoutConst.TEMPEST)

        self._checkout_result(upload_log_threads, "running upload_log", constant.TimeoutConst.UPLOAD)

        log.info("log_path is : %s" % log_path)
        return res

    def _checkout_result(self, threads, log_info, check_timeout):
        for thread in threads:
            thread.start()

        while check_timeout > 0:
            time.sleep(constant.TimeoutConst.INTERVAL)
            print log_info
            status_total = 0
            for thread in threads:
                # TODO: modify method of get thread status.
                status, res = thread.getRet()
                status_total = status_total|status
                print 'thread: status=' + str(status) + '&res=' + str(res)
                if status == 0 and res == 1:
                    for thread in threads:
                        self.terminate_thread(thread)
                    return 1
            print 'status_total:' + str(status_total)
            if status_total == 0:
                return 0

        if check_timeout <= 0:
            print 'timeout'
            return 1

        return 0


class UpgradeEngine(Engine):
    def __init__(self, pool_name, resource, mode, zuul_project, zuul_change_ids,
                 package, job_name):
        super(UpgradeEngine, self).__init__()
        self.pool_name = pool_name
        self.resource = resource
        self.mode = mode
        self.zuul_project = zuul_project
        self.zuul_change_ids = zuul_change_ids
        self.package = package
        self.job_name = job_name

    def run(self, fsp_trunk_url, version, zuul_project, zuul_change_ids, job_name, zuul_branch, build_tag, zuul_changes, run_tempest, gate_record, to_rollback):
        pxes, servers = self.get_pxes_and_servers(self.resource.nodes)
        if self.mode == 'PUB':
            res = self._sub_run(pxes, self.zuul_project,
                          self.zuul_change_ids, self.package, self.job_name, gate_record, to_rollback)
            return res
        else:
            pass

    def _sub_run(self, pxes, zuul_project, zuul_change_ids, package, job_name, gate_record, to_rollback):
        version_time = time.strftime("%Y%m%d%H%M%S", time.localtime())
        log_path = 'http://10.177.113.88/gate-pubcloud-do-upgrade/' + zuul_project + '/' + zuul_change_ids + '/' + version_time
        # log.info("log_path is : %s" % log_path)
        gate_record.log_path = log_path
        gate_record.save()
        # tool part
        try:
            arkapi.post_gerritinfo('', gate_record.env_id, gate_record.id, gate_record.jobname,
                                   gate_record.log_path, gate_record.patch, gate_record.project, '',
                                   gate_record.start_time, gate_record.type)
        except:
            pass

        upgrade_threads = []
        rollback_threads = []
        upload_log_threads = []
        for i in range(len(pxes)):
            upgrade_thread = UpgradeThread(self.pool_name, pxes[i], zuul_project, zuul_change_ids,
                                           package, job_name, "az" + str(i + 1), to_rollback)
            rollback_thread = RollbackThread(self.pool_name, pxes[i], "az" + str(i + 1))
            upload_log_thread = UploadLogThread_upgrade(self.pool_name, pxes[i], zuul_project, zuul_change_ids, "az" + str(i + 1), version_time)

            upgrade_threads.append(upgrade_thread)
            rollback_threads.append(rollback_thread)
            upload_log_threads.append(upload_log_thread)

        for thread in upgrade_threads:
            thread.start()

        for thread in upgrade_threads:
            while thread.is_alive(): thread.join(1)

        res_total_tmp = 0
        for thread in upgrade_threads:
            res = thread.getRet()
            res_total_tmp = res_total_tmp | res
        if res_total_tmp == 0 and to_rollback == 'True':
            for thread in rollback_threads:
                thread.start()

            for thread in rollback_threads:
                while thread.is_alive(): thread.join(1)

        for thread in upload_log_threads:
            thread.start()

        for thread in upload_log_threads:
            while thread.is_alive(): thread.join(1)

        res_total_upgrade = 0
        for thread in upgrade_threads:
            res = thread.getRet()
            res_total_upgrade = res_total_upgrade|res
            if res:
                print "=============================================================================================\n"
                print thread.getAz() + " upgrade failed!!!!!!!\n"
                tmp_pxe = thread.getPxe()
                shell = spur.SshShell(
                    hostname=tmp_pxe['ip'],
                    port=22,
                    username=tmp_pxe['username'],
                    password=tmp_pxe['password'],
                    missing_host_key=spur.ssh.MissingHostKey.accept
                )
                result = shell.run(["python", "/home/phantasos/phantasos/util/get_host_list.py"])
                print result.output
                print "=============================================================================================\n"
        res_total = res_total_upgrade

        if res_total == 0 and to_rollback == 'True':
            res_total_rollback = 0
            for thread in rollback_threads:
                res = thread.getRet()
                res_total_rollback = res_total_rollback|res
                if res:
                    print "=============================================================================================\n"
                    print thread.getAz() + " rollback failed!!!!!!!\n"
                    print "=============================================================================================\n"
            res_total = res_total|res_total_rollback
        log.info("log_path is : %s" % log_path)
        return res_total

    def revert(self):
        pxes, servers = self.get_pxes_and_servers(self.resource.nodes)

        revert_snapshot_threads = []
        for i in range(len(pxes)):
            revert_snapshot_thread = RevertSnapshotThread(self.pool_name, pxes[i])
            revert_snapshot_threads.append(revert_snapshot_thread)

        for thread in revert_snapshot_threads:
            thread.start()

        for thread in revert_snapshot_threads:
            thread.join()

        res_total = 0
        for thread in revert_snapshot_threads:
            res = thread.getRet()
            res_total = res_total | res
        return res_total


class PackageEngine(Engine):
    def __init__(self, pool_name, resource, mode, build_type, manifest_pre, manifest_name, zuul_project, zuul_change_ids, job_name):
        super(PackageEngine, self).__init__()
        self.pool_name = pool_name
        self.resource = resource
        self.mode = mode
        self.zuul_project = zuul_project
        self.zuul_change_ids = zuul_change_ids
        self.build_type = build_type
        self.job_name = job_name
        self.manifest_pre = manifest_pre
        self.manifest_name = manifest_name

    def run(self, fsp_trunk_url, version, zuul_project, zuul_change_ids, job_name, zuul_branch, build_tag, zuul_changes, run_tempest, gate_record, to_rollback):
        if self.build_type == 'apkg':
            pkg_path = 'http://100.114.201.17/' + str(zuul_project) + '/' + str(zuul_change_ids).replace(',', '/')
        else:
            pkg_path = 'http://100.114.201.17/' + str(zuul_project).replace('/', '-') + '_' + str(zuul_change_ids).replace(',', '-')
        log.info("pkg_path is : %s" % pkg_path)
        gate_record.log_path = pkg_path
        gate_record.save()
        # tool part
        try:
            arkapi.post_gerritinfo('', gate_record.env_id, gate_record.id, gate_record.jobname,
                                   gate_record.log_path, gate_record.patch, gate_record.project, '',
                                   gate_record.start_time, gate_record.type)
        except:
            pass

        if self.mode == 'PUB':
            tep_host = TepHostCliPackage(self.resource.nodes[0].ip,
                                         self.resource.nodes[0].username,
                                         self.resource.nodes[0].password)
            res = tep_host.build_for_package(self.pool_name, self.build_type, self.manifest_pre, self.manifest_name, zuul_project, zuul_change_ids, job_name, zuul_branch, build_tag, zuul_changes, 'az')
            return res
        else:
            pass


class ResultConsumer(object):
    def __init__(self, bare_resources):
        pass

    def __enter__(self):
        pass

    def __exit__(self):
        pass