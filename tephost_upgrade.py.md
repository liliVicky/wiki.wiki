import paramiko
import threading
import time


class UpgradeThread(threading.Thread):
    def __init__(self, pool_name, pxe, zuul_project, zuul_change_ids, packages, job_name, az, to_rollback):
        threading.Thread.__init__(self)
        self.pool_name = pool_name
        self.pxe = pxe
        self.zuul_project = zuul_project
        self.zuul_change_ids = zuul_change_ids
        self.packages = packages
        self.job_name = job_name
        self.res = 1
        self.az = az
        self.to_rollback = to_rollback

    def run(self):
        tep_host = TepHostCliUpgrade(self.pxe['ip'],
                                     self.pxe['username'],
                                     self.pxe['password'])

        self.res = tep_host.upgrade_fn_pubcloud_vt(self.pool_name, self.zuul_project,
                                        self.zuul_change_ids,
                                        self.packages, self.job_name, self.az, self.to_rollback)

    def getPxe(self):
        return self.pxe

    def getAz(self):
        return self.az

    def getRet(self):
        return self.res

class RollbackThread(threading.Thread):
    def __init__(self, pool_name, pxe, az):
        threading.Thread.__init__(self)
        self.pool_name = pool_name
        self.pxe = pxe
        self.res = 1
        self.az = az

    def run(self):
        tep_host = TepHostCliUpgrade(self.pxe['ip'],
                                     self.pxe['username'],
                                     self.pxe['password'])

        self.res = tep_host.rollback(self.pool_name, self.az)

    def getPxe(self):
        return self.pxe

    def getAz(self):
        return self.az

    def getRet(self):
        return self.res

class UploadLogThread(threading.Thread):

    def __init__(self, pool_name, pxe, zuul_project, zuul_change_ids, az, version_time):
        threading.Thread.__init__(self)
        self.pool_name = pool_name
        self.pxe = pxe
        self.zuul_project = zuul_project
        self.zuul_change_ids = zuul_change_ids
        self.status = 1
        self.res = 1
        self.az = az
        self.version_time = version_time

    def run(self):
        tep_host = TepHostCliUpgrade(self.pxe['ip'],
                                     self.pxe['username'],
                                     self.pxe['password'])
        self.res = tep_host.upload_log(self.pool_name, self.zuul_project, self.zuul_change_ids, self.az, self.version_time)
        self.status = 0

    def getRet(self):
        return self.status, self.res

class RevertSnapshotThread(threading.Thread):

    def __init__(self, pool_name, pxe):
        threading.Thread.__init__(self)
        self.pool_name = pool_name
        self.pxe = pxe
        self.res = 1

    def run(self):
        tep_host = TepHostCliUpgrade(self.pxe['ip'],
                                     self.pxe['username'],
                                     self.pxe['password'])
        self.res = tep_host.revert_snapshot()

    def getRet(self):
        return self.res


class TepHostCliUpgrade(object):
    def __init__(self, host, hostname='root', passwd='huawei@123'):
        self.host = host
        self.tepHost = paramiko.SSHClient()
        self.tepHost.set_missing_host_key_policy(paramiko.AutoAddPolicy())
        self.tepHost.connect(host, 22, hostname, passwd, timeout=10000)
        self.channel = self.tepHost.get_transport().open_session()

    def upgrade_fn_pubcloud_vt(self, pool_name, zuul_project, zuul_change_ids,
                               packages, job_name, az, to_rollback):
        commands = ''
        if pool_name == 'ARK' or pool_name == 'Physical':
            if pool_name == 'Physical' and az == 'az1':
                time.sleep(1500)
            pkg_path = 'http://100.114.201.17/' + str(zuul_project).replace('/', '-') + '_' + str(zuul_change_ids).replace(',', '-')
            if pool_name == 'ARK':
                commands += '\cp -prf /home/FSP_Nested_Virtualization/FSO_install/fso_test /home;'
            commands += 'echo "url is ' + pkg_path + '";' \
                       'cd /home;' \
                       'rm -rf /home/FSO-install;' \
                       'git clone http://cloudos-review.huawei.com/cloudos-infra/FSO-install/;' \
                       'rsync -vaP --exclude=".*" --exclude="config" /home/FSO-install/FSO_install/fso_test /home;' \
                       '\cp -prf /home/FSO-install/FSO_install/site-packages/* /usr/lib/python2.7/site-packages/;' \
                       '\cp -prf /home/FSO-install/FSO_install/site-packages/* /usr/lib64/python2.7/site-packages/;' \
                       'cd /home/fso_test/upg/test_normal;' \
                       'python do_create_dt_upg_ini.py;' \
                       'sed -i s/"^exclude = uvp_hostos"/"# exclude = uvp_hostos"/g /home/fso_test/config/upgrade.ini;'
            if to_rollback == 'True':
                commands += 'python do_upgrade.py --url ' + pkg_path + ' --reentry --redispatch 1 --pkg ' + packages
            else:
                commands += 'python do_upgrade.py --url ' + pkg_path + ' --commit --reentry --redispatch 1 --pkg ' + packages

        self.channel.exec_command(commands)

        res = self.channel_res(self.channel, az)
        return res

    def rollback(self, pool_name, az):
        commands = ''
        if pool_name == 'ARK' or pool_name == 'Physical':
            if pool_name == 'ARK':
                commands += 'cd /home;' \
                           'rm -rf cid_devcloud;' \
                           'git clone http://code.huawei.com/lWX458766/cid_devcloud.git;' \
                           'cd /home/cid_devcloud/init_install/;' \
                           'sh init_env.sh;' \
                           'pip install nose;'
            commands += 'sh /home/fso_test/runscript/upg_public_withFN/rollback.sh /home/fso_test fn_pubcloud_upgrade_vt'

        self.channel.exec_command(commands)

        res = self.channel_res(self.channel, az)
        return res

    def upload_log(self, pool_name, zuul_project, zuul_change_ids, az, version_time):
        path = ''
        commands = ''
        if pool_name == 'ARK' or pool_name == 'Physical':
            path = '/home/fso_test/'
        commands += 'cd /home/;' \
                   'rm -rf phantasos;' \
                   'git clone http://code.huawei.com/s00424258/phantasos.git;' \
                   'cd /home/phantasos/phantasos/util;' \
                   'python upload_hosts_log.py gate-pubcloud-do-upgrade/' + zuul_project + '/' + zuul_change_ids + ' ' + version_time + ' ' + az + ' ' + path

        self.channel.exec_command(commands)

        res = self.channel_res(self.channel, az)
        return res

    def host_reboot(self):
        commands = 'reboot'

        self.channel.exec_command(commands)

        res = self.channel_res(self.channel, 'az')
        return res

    def revert_snapshot(self):
        snapshot = 'U30'
        commands = 'setenforce 0;' \
                   'systemctl stop firewalld;' \
                   'rm -rf /home/fso_test/log/*;' \
                   'echo "ss_name is ' + snapshot + '";' \
                   'cd /home/fso_test/setup;' \
                   'python test_snapshot_operator.py --ac revert --ss ' + snapshot

        self.channel.exec_command(commands)

        res = self.channel_res(self.channel, 'az')
        return res

    def channel_res(self, channel, az):
        res = 0
        while True:
            if channel.exit_status_ready():
                if channel.recv_exit_status() != 0:
                    res = 1
                break
            if channel.recv_ready():
                print channel.recv(1024)
            if channel.recv_stderr_ready():
                print channel.recv_stderr(1024)
        return res

    def __del__(self):
        self.tepHost.close()
