import paramiko
import json
import threading


class DownloadThread(threading.Thread):

    def __init__(self, pool_name, pxe, server, az):
        threading.Thread.__init__(self)
        self.pool_name = pool_name
        self.pxe = pxe
        self.server = server
        self.status = 1
        self.res = 1
        self.az = az

    def run(self):
        tepHost = TepHostCli(self.pxe['ip'],
                             self.pxe['username'],
                             self.pxe['password'])
        self.res = tepHost.pub_download(self.pool_name, self.az)
        if self.res == 0:
            tepHost = TepHostCli(self.pxe['ip'],
                                 self.pxe['username'],
                                 self.pxe['password'])
            self.res = tepHost.pub_convert(self.pool_name, self.server, self.az)
        self.status = 0

    def getRet(self):
        return self.status, self.res


class InstallThread(threading.Thread):

    def __init__(self, pool_name, pxe, az):
        threading.Thread.__init__(self)
        self.pool_name = pool_name
        self.pxe = pxe
        self.status = 1
        self.res = 1
        self.az = az

    def run(self):
        tepHost = TepHostCli(self.pxe['ip'],
                             self.pxe['username'],
                             self.pxe['password'])
        self.res = tepHost.pub_init_network(self.pool_name, self.az)
        if self.res == 0:
            tepHost = TepHostCli(self.pxe['ip'],
                                 self.pxe['username'],
                                 self.pxe['password'])
            self.res = tepHost.pub_install_deploy(self.pool_name, self.az)
        self.status = 0

    def getRet(self):
        return self.status, self.res


class ConfigThread(threading.Thread):

    def __init__(self, pool_name, pxe, az):
        threading.Thread.__init__(self)
        self.pool_name = pool_name
        self.pxe = pxe
        self.status = 1
        self.res = 1
        self.az = az

    def run(self):
        tep_host = TepHostCli(self.pxe['ip'],
                             self.pxe['username'],
                             self.pxe['password'])
        self.res = tep_host.pub_config(self.pool_name, self.az)
        self.status = 0

    def getRet(self):
        return self.status, self.res

class TempestThread(threading.Thread):

    def __init__(self, pool_name, pxe, az):
        threading.Thread.__init__(self)
        self.pool_name = pool_name
        self.pxe = pxe
        self.status = 1
        self.res = 1
        self.az = az

    def run(self):
        tep_host = TepHostCli(self.pxe['ip'],
                             self.pxe['username'],
                             self.pxe['password'])
        self.res = tep_host.pub_run_tempest(self.pool_name, self.az)
        self.status = 0

    def getRet(self):
        return self.status, self.res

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
        tep_host = TepHostCli(self.pxe['ip'],
                             self.pxe['username'],
                             self.pxe['password'])
        self.res = tep_host.pub_upload_log(self.pool_name, self.zuul_project, self.zuul_change_ids, self.az, self.version_time)
        self.status = 0

    def getRet(self):
        return self.status, self.res

class TepHostCli(object):

    def __init__(self, host, hostname='root',passwd='huawei@123'):
        self.host = host
        self.tepHost = paramiko.SSHClient()
        self.tepHost.set_missing_host_key_policy(paramiko.AutoAddPolicy())
        self.tepHost.connect(host, 22, hostname, passwd, timeout=10000)
        self.channel = self.tepHost.get_transport().open_session()

    def pub_download(self, pool_name, az):
        commands = ''
        if pool_name == 'ARK':
            commands = 'cd /home/;' \
                       'rm -rf FSO-install;' \
                       'git clone http://cloudos-review.huawei.com/cloudos-infra/FSO-install;'
        elif pool_name == 'Physical':
            commands = ''

        self.channel.exec_command(commands)

        res = self.channel_res(self.channel, az)
        return res

    def pub_convert(self, pool_name, stack_info, az):
        commands = ''
        if pool_name == 'ARK':
            commands = 'cd /home/;' \
                       'rm -rf FSP_Nested_Virtualization;' \
                       'git clone http://code.huawei.com/CICD_OpenStack_AutoTest/FSP_Nested_Virtualization.git;' \
                       'cd /home/FSP_Nested_Virtualization/script/;' \
                       'export stack_info=\'' + json.dumps(stack_info) + '\';python convert_fusionsphere.py stack_info /home/FSP_Nested_Virtualization/FSO_install/fso_test/config/sample/env_info_' + az + '.ini'
        elif pool_name == 'Physical':
            commands = ''

        self.channel.exec_command(commands)

        res = self.channel_res(self.channel, az)
        return res

    def pub_init_network(self, pool_name, az):
        commands = ''
        if pool_name == 'ARK':
            if az == 'az1':
                commands += 'function route()\n' \
                            '{\n' \
                            'local result1=$(ip route add 2.0.0.0/8 via 1.11.12.1)\n' \
                            'if [ "$result1" != "0" ]; then\n' \
                            'ip route del 2.0.0.0/8 via 1.11.12.1\n' \
                            'ip route add 2.0.0.0/8 via 1.11.12.1\n' \
                            'fi\n' \
                            'local result2=$(ip route add 3.0.0.0/8 via 1.11.12.1)\n' \
                            'if [ "$result2" != "0" ]; then\n' \
                            'ip route del 3.0.0.0/8 via 1.11.12.1\n' \
                            'ip route add 3.0.0.0/8 via 1.11.12.1\n' \
                            'fi\n' \
                            '}\n' \
                            'route;'
            commands += 'echo 1 > /proc/sys/net/ipv4/ip_forward;' \
                        'iptables -t nat -F;' \
                        'iptables -t nat -A PREROUTING -p tcp --dport 8890 -j DNAT --to-destination 172.28.9.42;' \
                        'iptables -t nat -A POSTROUTING -p tcp -d 172.28.9.42 --dport 8890 -j SNAT --to-source 172.28.15.127;' \
                        'iptables -t nat -A  PREROUTING -p tcp --dport 2222 -j DNAT --to-destination 172.28.0.2:22;' \
                        'iptables -t nat -A POSTROUTING -p tcp -d 172.28.0.2 --dport 22 -j SNAT --to-source 172.28.15.127;' \
                        'iptables -t nat -A PREROUTING -p tcp --dport 8002 -j  DNAT --to-destination 172.28.8.11:6080;' \
                        'iptables -t nat -A POSTROUTING -p tcp -d 172.28.8.11 --dport 6080 -j SNAT --to-source 172.28.15.127;' \
                        'iptables -F;' \
                        'setenforce 0'
        elif pool_name == 'Physical':
            commands = ''

        self.channel.exec_command(commands)

        res = self.channel_res(self.channel, az)
        return res

    def pub_install_deploy(self, pool_name, az):
        commands = ''
        if pool_name == 'ARK':
            commands = 'rm -rf /usr/lib64/python2.7/site-packages/f*;' \
                       'cp -rf /home/FSP_Nested_Virtualization/FSO_install/site-packages/* /usr/lib64/python2.7/site-packages/;' \
                       'rm -rf /home/FSP_Nested_Virtualization/FSO_install/fso_test/config/deploy_dt.ini;' \
                       'cp -rf /home/FSP_Nested_Virtualization/FSO_install/fso_test/config/sample/deploy_dt_ordinary_' + az + '.ini /home/FSP_Nested_Virtualization/FSO_install/fso_test/config/deploy_dt.ini;' \
                       'rm -rf /home/FSP_Nested_Virtualization/FSO_install/fso_test/config/env_info.ini;' \
                       'cp -rf /home/FSP_Nested_Virtualization/FSO_install/fso_test/config/sample/env_info_' + az + '.ini  /home/FSP_Nested_Virtualization/FSO_install/fso_test/config/env_info.ini;' \
                       'cd /home/FSP_Nested_Virtualization/FSO_install/fso_test/setup/;' \
                       'python test_download.py;' \
                       'python test_setup.py;' \
                       'python test_dt_deploy.py'
        elif pool_name == 'Physical':
            commands = 'cd /home/fso_test/setup;' \
                       'python test_download.py http://10.186.55.179/CloudOS/V100R006C10/Realse_pkg/U10/;' \
                       'setenforce 0;' \
                       'systemctl stop firewalld;' \
                       'rm /home/fso_test/log/version.ini -f;' \
                       'python test_setup.py;' \
                       'python test_dt_deploy.py;'

        self.channel.exec_command(commands)

        res = self.channel_res(self.channel, az)
        return res

    def pub_config(self, pool_name, az):
        commands = ''
        if pool_name == 'ARK':
            commands = 'python /home/FSP_Nested_Virtualization/FSO_install/fso_test/setup/test_dt_config_network.py'
        elif pool_name == 'Physical':
            commands = 'cd /home/fso_test/setup;' \
                       'python test_dt_config.py'

        self.channel.exec_command(commands)

        res = self.channel_res(self.channel, az)
        return res

    def pub_run_tempest(self, pool_name, az):
        commands = ''
        if pool_name == 'ARK':
            if az == 'az1':
                commands = 'mkdir -p /root/.pip;' \
                           'cd /root/.pip;' \
                           'touch pip.conf;' \
                           'echo "[global]" > pip.conf;' \
                           'echo "trusted-host=rnd-mirrors.huawei.com" >> pip.conf;' \
                           'echo "index-url=http://rnd-mirrors.huawei.com/pypi/simple/" >> pip.conf;' \
                           'yum install -y python-pip;' \
                           'pip uninstall -y tempest;' \
                           'pip install tempest;' \
                           'pip uninstall -y keystoneauth1;' \
                           'pip install keystoneauth1;' \
                           'yum install -y postgresql-devel;' \
                           'yum install -y python-devel;' \
                           'pip install psycopg2;' \
                           'pip install sqlalchemy;' \
                           'pip uninstall -y testrepository;' \
                           'pip install testrepository;' \
                           'pip uninstall -y os-testr;' \
                           'pip install os-testr;' \
                           'cd /root;' \
                           'rm -rf x-men/;' \
                           'git clone http://ci-git.huawei.com/cloudos-infra/x-men;' \
                           'sh x-men/tempest/for_vt/run_fi_hlt_for_smoke.sh 1.11.11.2 Huawei@CLOUD8!;'
        elif pool_name == 'Physical':
            pass

        self.channel.exec_command(commands)

        res = self.channel_res(self.channel, az)
        return res

    def pub_upload_log(self, pool_name, zuul_project, zuul_change_ids, az, version_time):
        path = ''
        if pool_name == 'ARK':
            path = '/home/FSP_Nested_Virtualization/FSO_install/fso_test/'
        elif pool_name == 'Physical':
            path = '/home/fso_test/'
        commands = 'cd /home/;' \
                   'rm -rf phantasos;' \
                   'git clone http://code.huawei.com/s00424258/phantasos.git;' \
                   'cd /home/phantasos/phantasos/util;' \
                   'python upload_hosts_log.py gate-pubcloud-do-install/' + zuul_project + '/' + zuul_change_ids + ' ' + version_time + ' ' + az + ' ' + path

        self.channel.exec_command(commands)

        res = self.channel_res(self.channel, az)
        return res

    def nfv_deploy(self, stack_info):
        commands = 'cd /home;' \
                   'rm -rf yanfayun;' \
                   'git clone http://yWX442411@code-xa.huawei.com/yWX442411/yanfayun.git;' \
                   'cd /home/yanfayun/script/;' \
                   'export stack_info=\'' + json.dumps(stack_info) + '\';python convert_fusionsphere.py stack_info /home/yanfayun/FSO_install/fso_test/config/env_info.ini;' \
                   'rm -rf /usr/lib64/python2.7/site-packages/f*;' \
                   'cp -rf /home/yanfayun/FSO_install/site-packages/* /usr/lib64/python2.7/site-packages/;' \
                   'cd /home/yanfayun/FSO_install/fso_test/setup/;' \
                   'python test_download.py;' \
                   'python test_setup.py;' \
                   'python test_nfv_deploy.py'

        self.channel.exec_command(commands)

        res = self.channel_res(self.channel, '')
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