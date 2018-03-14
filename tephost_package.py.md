import paramiko
import phantasos.common.log as log


class TepHostCliPackage(object):
    def __init__(self, host, hostname='root', passwd='huawei@123'):
        self.host = host
        self.tepHost = paramiko.SSHClient()
        self.tepHost.set_missing_host_key_policy(paramiko.AutoAddPolicy())
        self.tepHost.connect(host, 22, hostname, passwd, timeout=10000)
        self.transport = self.tepHost.get_transport()
        self.transport.set_keepalive(20)
        self.channel = self.transport.open_session()
        self.channel.settimeout(3600)

    def build_for_package(self, pool_name, build_type, manifest_pre, manifest_name, zuul_project, zuul_change_ids, job_name, zuul_branch, build_tag, zuul_changes, az):
        commands = ''
        if pool_name == 'ARK':
            commands = 'cat /etc/hosts |grep szxsvn15-rd;' \
                       'sed -i s/".*szxsvn15-rd.*"/"10.1.27.193 szxsvn15-rd"/g /etc/hosts;' \
                       'cat /etc/hosts |grep szxsvn15-rd;' \
                       'cat << EOF | sudo tee /etc/resolv.conf\n' \
                       'search huawei.com\n' \
                       'nameserver 10.72.255.100\n' \
                       'nameserver 10.72.55.82\n' \
                       'nameserver 10.98.48.39\n' \
                       'EOF\n' \
                       'sudo chmod 777 /etc/resolv.conf;'
        elif pool_name == 'Physical':
            pass
        if build_type == 'apkg' or build_type == 'spb':
            if pool_name == 'ARK':
                commands += 'sudo rm -rf /etc/yum.repos.d/*;' \
                           'sudo pip install git+http://code.huawei.com/cloudos-infra/apkg.git -U;' \
                           'sudo apkg platform-init;' \
                           'sudo apkg create-build-env;' \
                           'sudo apkg make-patches-pool  -p ' + zuul_change_ids.split(',')[0] + ' -o euler -B /apkg -y manifest.yml -m http://code.huawei.com/cloudos/' + manifest_name + '.git --upload --upload-ip 100.114.201.17;'
            elif pool_name == 'Physical':
                pass
        if build_type == 'spb':
            if pool_name == 'ARK':
                commands += 'export MANIFEST_NAME="' + manifest_name + '";' \
                           'export WORKSPACE="/apkg";' \
                           'export ZUUL_CHANGE_IDS="' + zuul_change_ids + '";' \
                           'export ZUUL_CHANGE="' + zuul_change_ids.split(',')[0] + '";' \
                           'export ZUUL_PROJECT="' + zuul_project + '";' \
                           'cd /root;' \
                           'sudo git clone http://code.huawei.com/cloudos-infra/FSO-build.git;' \
                           'sudo -E sh -x FSO-build/personalbuild/script/src_personal_build.sh upload_ip=100.114.201.17;'
            elif pool_name == 'Physical':
                pass
        if build_type == 'packages-pool':
            if pool_name == 'ARK':
                commands += 'function make_pool\n' \
                           '{\n' \
                           '#!/bin/bash\n' \
                           'set -x\n' \
                           'set -eo\n' \
                           'sudo rm -rf /etc/yum.repos.d/*;' \
                           'export ZUUL_CHANGE="' + zuul_change_ids.split(',')[0] + '";' \
                           'sudo pip install git+http://cloudos-review.huawei.com/cloudos-infra/apkg.git\n' \
                           'sudo apkg platform-init\n' \
                           'sudo -E apkg prepare-local-env -b ' + zuul_branch + ' -B /apkg -m http://code.huawei.com/cloudos/' + manifest_name + '.git -N\n' \
                           'sudo -E apkg pull-patch -b ' + zuul_branch + ' -B /apkg -m http://code.huawei.com/cloudos/' + manifest_name + '.git\n' \
                           'sudo -E apkg prepare-local-env -b ' + zuul_branch + ' -B /apkg -m http://code.huawei.com/cloudos/' + manifest_name + '.git -d\n' \
                           'sudo -E apkg make-pool -b ' + zuul_branch + ' -B /apkg -m http://code.huawei.com/cloudos/' + manifest_name + '.git --local\n' \
                           '}\n' \
                           'function upload_log\n' \
                           '{\n' \
                           'cd /apkg/HW_DLRN/data\n' \
                           'sudo tar -zcvf /apkg/HW_DLRN/data/log_' + build_tag + '.tar.gz repos\n' \
                           'sudo chmod 755 /apkg/HW_DLRN/data/log_' + build_tag + '.tar.gz\n' \
                           'sudo scp /apkg/HW_DLRN/data/log_' + build_tag + '.tar.gz root@100.114.201.17:/repo/gate-make-pool-log/\n' \
                           'echo "################### [ERROR] Failed log download #####################"\n' \
                           'echo "build_log_download: http://100.114.201.17/gate-make_pool-log/log_' + build_tag + '.tar.gz"\n' \
                           '}\n' \
                           'make_pool || upload_log;' \
                           'export MANIFEST_NAME="' + manifest_name + '";' \
                           'export WORKSPACE="/apkg";' \
                           'export ZUUL_CHANGE_IDS="' + zuul_change_ids + '";' \
                           'export ZUUL_CHANGE="' + zuul_change_ids.split(',')[0] + '";' \
                           'export ZUUL_PROJECT="' + zuul_project + '";' \
                           'cd /root;' \
                           'sudo git clone http://code.huawei.com/cloudos-infra/FSO-build.git;' \
                           'sudo -E sh -x FSO-build/personalbuild/script/src_personal_build.sh upload_ip=100.114.201.17;'
            elif pool_name == 'Physical':
                pass
        if build_type == 'FSO-build':
            if pool_name == 'ARK':
                commands += 'set -x;' \
                            'sudo rm -rf /etc/yum.repos.d/*;' \
                            'sudo pip install git+http://code.huawei.com/cloudos-infra/apkg.git -U;' \
                            'sudo apkg platform-init;' \
                            'sudo apkg prepare-local-env -B /apkg -b master -y manifest.yml -m http://code.huawei.com/cloudos/FusionIntegration.git;' \
                            'sudo apkg make-pool -B /apkg -o euler -y manifest.yml -m http://code.huawei.com/cloudos/FusionIntegration.git --local;' \
                            'export MANIFEST_NAME="FusionIntegration";' \
                            'export WORKSPACE="/apkg";' \
                            'export ZUUL_CHANGE_IDS="' + zuul_change_ids + '";' \
                            'export ZUUL_CHANGE="' + zuul_change_ids.split(',')[0] + '";' \
                            'export ZUUL_PROJECT="' + zuul_project + '";' \
                            'sudo git config --global user.name "liyong";' \
                            'sudo git config --global user.email "liyong97@huawei.com";' \
                            'sudo git clone http://code.huawei.com/cloudos-infra/FSO-build.git;' \
                            'cd FSO-build/;' \
                            'sudo git pull --no-edit http://cloudos-review.huawei.com/cloudos-infra/FSO-build.git ' + zuul_changes.split(":")[2] + ';' \
                            'cd ..;' \
                            'sudo cat FSO-build/personalbuild/script/src_personal_build.sh;' \
                            'sudo -E sh -x FSO-build/personalbuild/script/src_personal_build.sh upload_ip=100.114.201.17;'
            elif pool_name == 'Physical':
                pass
        if build_type == 'spb-build':
            if pool_name == 'ARK':
                commands += 'set -x;' \
                            'cd /apkg;' \
                            'if [ -d spb ]; then sudo rm -rf spb/; fi\n' \
                            'git config --global user.name zhaole;' \
                            'git config --global user.email zhaole2@huawei.com;' \
                            'git clone http://ci-git.huawei.com/cloudos/spb;' \
                            'cd /apkg/spb/packages/script;' \
                            'git checkout ' + zuul_branch + ';' \
                            'git clean -d -f;' \
                            'git pull --no-edit http://cloudos-review.huawei.com/cloudos/spb ' + zuul_changes.split(":")[2] + ';' \
                            'sudo python build_all_packages_main.py;' \
                            'exit_status=$?;' \
                            'timenow=$(date +%Y%m%d%H%M%S);' \
                            'out_dir="' + str(zuul_project).replace('/', '-') + '_' + str(zuul_change_ids).replace(',', '-') + '_packages_all";' \
                            'mkdir -p /apkg/spb/$out_dir/$timenow;' \
                            'cp -rf /apkg/spb/packages/log  /apkg/spb/$out_dir/$timenow/log;' \
                            'cp -rf /apkg/spb/version_path  /apkg/spb/$out_dir/$timenow/version_path;' \
                            'sudo chmod -R 777 /apkg/spb/$out_dir;' \
                            'sudo scp -r /apkg/spb/$out_dir @100.114.201.17:/repo;' \
                            'echo "http://100.114.201.17/$out_dir";' \
                            'exit $exit_status;'
            elif pool_name == 'Physical':
                pass

        if build_type == 'spb-package-build':
            if pool_name == 'ARK':
                commands += 'set -x;' \
                            'export WORKSPACE="/apkg";' \
                            'export ZUUL_CHANGE_IDS="' + zuul_change_ids + '";' \
                            'export ZUUL_CHANGE="' + zuul_change_ids.split(',')[0] + '";' \
                            'export ZUUL_PROJECT="' + zuul_project + '";' \
                            'export ZUUL_BRANCH="' + zuul_branch + '";' \
                            'export ZUUL_CHANGES="' + zuul_changes + '";' \
                            'sudo git clone http://code.huawei.com/cloudos-infra/FSO-build.git;' \
                            'sudo -E sh -x FSO-build/personalbuild/script/spb_personal_build.sh 100.114.201.17;'
            elif pool_name == 'Physical':
                pass

        if build_type == 'spb-for-decouple':
            if pool_name == 'ARK':
                commands += 'sudo rm -rf /etc/yum.repos.d/*;' \
                            'sudo pip install git+http://code.huawei.com/cloudos-infra/apkg.git -U;' \
                            'echo "export BUILD_NUMBER=1;export BUILD_VERSION=0" > /apkg/build_env_variables;' \
                            'sudo apkg platform-init;' \
                            'sudo apkg create-build-env;' \
                            'export ENV_USE_FAST_SVN=True;' \
                            'sudo apkg make-patches-pool  -p ' + zuul_change_ids.split(',')[0] + ' -o euler -B /apkg -y manifest.yml -m http://code.huawei.com/' + manifest_pre + '/' + manifest_name + '.git -s http://repository.inhuawei.com/repo --upload --upload-ip 100.114.201.17;' \
                            'export MANIFEST_NAME="' + manifest_name + '";' \
                            'export WORKSPACE="/apkg";' \
                            'export ZUUL_CHANGE_IDS="' + zuul_change_ids + '";' \
                            'export ZUUL_CHANGE="' + zuul_change_ids.split(',')[0] + '";' \
                            'export ZUUL_PROJECT="' + zuul_project + '";' \
                            'cd /root;' \
                            'sudo git clone http://code.huawei.com/cloudos-infra/FSO-build.git;' \
                            'sudo -E sh -x FSO-build/personalbuild/script/src_personal_build.sh upload_ip=100.114.201.17 decouple=True;'
            elif pool_name == 'Physical':
                pass

        if build_type == 'packages-pool-for-decouple':
            if pool_name == 'ARK':
                commands += 'function make_pool\n' \
                           '{\n' \
                           '#!/bin/bash\n' \
                           'set -x\n' \
                           'set -eo\n' \
                           'sudo rm -rf /etc/yum.repos.d/*;' \
                           'export ZUUL_CHANGE="' + zuul_change_ids.split(',')[0] + '";' \
                           'sudo pip install git+http://cloudos-review.huawei.com/cloudos-infra/apkg.git\n' \
                           'echo "export BUILD_NUMBER=1;export BUILD_VERSION=0" > /apkg/build_env_variables\n' \
                           'sudo apkg platform-init\n' \
                           'sudo -E apkg prepare-local-env -b ' + zuul_branch + ' -B /apkg -m http://code.huawei.com/' + manifest_pre + '/' + manifest_name + '.git -N\n' \
                           'sudo -E apkg pull-patch -b ' + zuul_branch + ' -B /apkg -m http://code.huawei.com/' + manifest_pre + '/' + manifest_name + '.git\n' \
                           'sudo -E apkg prepare-local-env -b ' + zuul_branch + ' -B /apkg -m http://code.huawei.com/' + manifest_pre + '/' + manifest_name + '.git -d\n' \
                           'sudo -E apkg make-pool -b ' + zuul_branch + ' -B /apkg -m http://code.huawei.com/' + manifest_pre + '/' + manifest_name + '.git --local\n' \
                           '}\n' \
                           'function upload_log\n' \
                           '{\n' \
                           'cd /apkg/HW_DLRN/data\n' \
                           'sudo tar -zcvf /apkg/HW_DLRN/data/log_' + build_tag + '.tar.gz repos\n' \
                           'sudo chmod 755 /apkg/HW_DLRN/data/log_' + build_tag + '.tar.gz\n' \
                           'sudo scp /apkg/HW_DLRN/data/log_' + build_tag + '.tar.gz root@100.114.201.17:/repo/gate-make-pool-log/\n' \
                           'echo "################### [ERROR] Failed log download #####################"\n' \
                           'echo "build_log_download: http://100.114.201.17/gate-make_pool-log/log_' + build_tag + '.tar.gz"\n' \
                           '}\n' \
                           'make_pool || upload_log;' \
                           'export MANIFEST_NAME="' + manifest_name + '";' \
                           'export WORKSPACE="/apkg";' \
                           'export ZUUL_CHANGE_IDS="' + zuul_change_ids + '";' \
                           'export ZUUL_CHANGE="' + zuul_change_ids.split(',')[0] + '";' \
                           'export ZUUL_PROJECT="' + zuul_project + '";' \
                           'cd /root;' \
                           'sudo git clone http://code.huawei.com/cloudos-infra/FSO-build.git;' \
                           'sudo -E sh -x FSO-build/personalbuild/script/src_personal_build.sh upload_ip=100.114.201.17 decouple=True;'
            elif pool_name == 'Physical':
                pass

        if build_type == 'manifest-apkg-for-decouple':
            if pool_name == 'ARK':
                commands += 'function make_pool\n' \
                           '{\n' \
                           '#!/bin/bash\n' \
                           'set -x\n' \
                           'set -eo\n' \
                           'sudo rm -rf /etc/yum.repos.d/*;' \
                           'export ZUUL_CHANGE="' + zuul_change_ids.split(',')[0] + '";' \
                           'sudo pip install git+http://cloudos-review.huawei.com/cloudos-infra/apkg.git\n' \
                           'echo "export BUILD_NUMBER=1;export BUILD_VERSION=0" > /apkg/build_env_variables\n' \
                           'sudo apkg platform-init\n' \
                           'sudo -E apkg prepare-local-env -b ' + zuul_branch + ' -B /apkg -m http://code.huawei.com/' + manifest_pre + '/' + manifest_name + '.git -N\n' \
                           'sudo -E apkg pull-patch -b ' + zuul_branch + ' -B /apkg -m http://code.huawei.com/' + manifest_pre + '/' + manifest_name + '.git\n' \
                           'sudo -E apkg prepare-local-env -b ' + zuul_branch + ' -B /apkg -m http://code.huawei.com/' + manifest_pre + '/' + manifest_name + '.git -d\n' \
                           'sudo -E apkg make-pool -b ' + zuul_branch + ' -B /apkg -m http://code.huawei.com/' + manifest_pre + '/' + manifest_name + '.git --local\n' \
                           '}\n' \
                           'function upload_log\n' \
                           '{\n' \
                           'cd /apkg/HW_DLRN/data\n' \
                           'sudo tar -zcvf /apkg/HW_DLRN/data/log_' + build_tag + '.tar.gz repos\n' \
                           'sudo chmod 755 /apkg/HW_DLRN/data/log_' + build_tag + '.tar.gz\n' \
                           'sudo scp /apkg/HW_DLRN/data/log_' + build_tag + '.tar.gz root@100.114.201.17:/repo/gate-make-pool-log/\n' \
                           'echo "################### [ERROR] Failed log download #####################"\n' \
                           'echo "build_log_download: http://100.114.201.17/gate-make_pool-log/log_' + build_tag + '.tar.gz"\n' \
                           '}\n' \
                           'make_pool;' \
                           'ret=$?;' \
                           'upload_log;' \
                           'exit $ret;'
            elif pool_name == 'Physical':
                pass

        if build_type == 'apkg-for-decouple':
            if pool_name == 'ARK':
                commands += 'sudo rm -rf /etc/yum.repos.d/*;' \
                           'sudo pip install git+http://code.huawei.com/cloudos-infra/apkg.git -U;' \
                           'sudo apkg platform-init;' \
                           'sudo apkg create-build-env;' \
                           'export ENV_USE_FAST_SVN=True;' \
                           'sudo apkg make-patches-pool  -p ' + zuul_change_ids.split(',')[0] + ' -o euler -B /apkg -y manifest.yml -m http://code.huawei.com/' + manifest_pre + '/' + manifest_name + '.git -s http://repository.inhuawei.com/repo --upload --upload-ip 100.114.201.17;'
            elif pool_name == 'Physical':
                pass

        if build_type == 'test':
            if pool_name == 'ARK':
                commands += 'sudo rm -rf /etc/yum.repos.d/*;' \
                           'sudo pip install git+http://code.huawei.com/cloudos-infra/apkg.git -U;' \
                           'sudo apkg platform-init;' \
                           'sudo apkg create-build-env;' \
						   'export ENV_USE_FAST_SVN=True;' \
                           'sudo apkg make-patches-pool  -p ' + zuul_change_ids.split(',')[0] + ' -o euler -B /apkg -y manifest.yml -m http://code.huawei.com/cloudos/' + manifest_name + '.git -s http://repository.inhuawei.com/repo --upload --upload-ip 100.114.201.17;'
            elif pool_name == 'Physical':
                pass


        self.channel.exec_command(commands)

        res = self.channel_res(self.channel, az)
        return res

    def host_clear(self):
        commands = 'kill -9 $(ps -ef | grep dlrn | grep -v grep |awk \'{print $2}\') || echo "kill dlrn";' \
                   'for i in $(seq 1 10)\n' \
                   'do\n' \
                   '  echo "<-----------umount in "$i" time---------->"\n' \
                   '  mps=$(mount | grep "mock/dlrn" | grep -v grep | awk \'{print $3}\')\n' \
                   '  if [ -z "$mps" ];then\n' \
                   '      echo "done!"\n' \
                   '      break\n' \
                   '  fi\n' \
                   '  umount $mps\n' \
                   'done\n' \
                   'temps=$(mount | grep "mock/dlrn" | grep -v grep |awk \'{print $3}\')\n' \
                   'if [ -n "$temps" ];then\n' \
                   '    echo "failed in umount"$temps\n' \
                   '    reboot\n' \
                   'fi\n' \
                   'echo "umount mock";' \
                   'rm /var/lib/mock/* -rf;' \
                   'rm /var/cache/mock/* -rf;' \
                   'rm /var/cache/yum/* -rf;' \
                   'rm /var/lib/mock/* -rf;' \
                   'rm /var/cache/mock/* -rf;' \
                   'rm /var/cache/yum/* -rf;' \
                   'rm /tmp/* -rf || echo "Cant Remove /tmp/*";' \
                   'rm -rf /root/FSO-build;' \
                   'rm -rf /apkg/*;' \
                   'rm -rf /root/.apkg.json;'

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
