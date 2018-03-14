
import datetime
import os
import signal
import phantasos.common.log as log
import phantasos.constant as constant
import redis
import sys
import time

from basecommands import BaseCommands
from functools import partial
from phantasos.cli import cliutils
from phantasos.task.signal_handler import teminate_handler
# from phantasos.task.signal_handler import get_resource_exit_handler
from phantasos.db.model import Gate_Record, Branch_Whitelist
from phantasos.module.resource_pool import ResourcePool


# Configure our redis client
# r = redis.Redis(
#     host='localhost',
#     port=6379
# )

class ResourceCommands(BaseCommands):
    def __init__(self):
        super(ResourceCommands, self).__init__()
        log.init("phantasos", file_path="/var/log/phantasos/phantasos.log")

    @cliutils.args("--mode", dest="mode", type=str,
                   required=True, help="type of resource")
    @cliutils.args("--pool-type", dest="pool_type", type=str,
                   required=True, help="type of resource pool")
    def apply_bare(self, papi, pool_type, mode):
        resource_pool = ResourcePool()
        resource = resource_pool.get_resource_randomly(pool_type, mode, 'bare')

        if not resource:
            log.info("No available resource.")
            exit(1)

    @cliutils.args("--mode", dest="mode", type=str,
                   required=True, help="type of resource")
    @cliutils.args("--pool-type", dest="pool_type", type=str,
                   required=True, help="type of resource pool")
    def apply_installed(self, papi, pool_type, mode):
        resource_pool = ResourcePool()
        resource = resource_pool.get_resource_randomly(pool_type, mode, 'installed')

        if not resource:
            log.info("No available resource.")
            exit(1)

    @cliutils.args("--mode", dest="mode", type=str,
                   required=True, help="type of resource")
    @cliutils.args("--pool-type", dest="pool_type", type=str,
                   required=True, help="type of resource pool")
    @cliutils.args("--build-type", dest="build_type", type=str,
                   required=True, help="type of build package")
    @cliutils.args("--manifest-pre", dest="manifest_pre", type=str,
                   required=False, help="manifest pre name of build package")
    @cliutils.args("--manifest-name", dest="manifest_name", type=str,
                   required=True, help="manifest name of build package")
    @cliutils.args("--zuul-project", dest="zuul_project", type=str,
                   required=False, help="Zuul project parameter")
    @cliutils.args("--zuul-change-ids", dest="zuul_change_ids", type=str,
                   required=False, help="Zuul change ids")
    @cliutils.args("--job-name", dest="job_name", type=str,
                   required=False, help="Zuul Job Name")
    @cliutils.args("--zuul-branch", dest="zuul_branch", type=str,
                   required=False, help="Zuul Branch")
    @cliutils.args("--build-tag", dest="build_tag", type=str,
                   required=False, help="Build Tag")
    @cliutils.args("--zuul-changes", dest="zuul_changes", type=str,
                   required=False, help="Zuul Changes")
    def package(self, papi, pool_type, mode, build_type, manifest_name,
                zuul_project=None, zuul_change_ids=None, job_name=None,
                zuul_branch='master', build_tag=None, zuul_changes=None, manifest_pre=None):

        parameters = {"ZUUL_PROJECT": zuul_project,
                      "ZUUL_CHANGE_IDS": zuul_change_ids,
                      "JOB_NAME": job_name,
                      "ZUUL_BRANCH": zuul_branch,
                      "BUILD_TAG": build_tag,
                      "ZUUL_CHANGES": zuul_changes}

        # add to queue
        # r.lpush('phantasos_package', zuul_change_ids)

        # signal.signal(signal.SIGTERM, partial(get_resource_exit_handler, r, 'phantasos_package', zuul_change_ids))

        # if Branch_Whitelist.select().where(Branch_Whitelist.branch.contains(zuul_branch)).count() == 0:
        #     reload(sys)
        #     sys.setdefaultencoding("utf-8")
        #     log.info("========================================================================================\n"
        #              "%s %s\n\"%s\"属线下分支，而当前门禁使用的资源为线上研发云资源池，请按照wiki：\n"
        #              "http://3ms.huawei.com/km/blogs/details/5342379\n适配rdo资源池门禁，"
        #              "造成不便，请谅解；若有疑问，请联系h00417896\n" % (zuul_project, zuul_change_ids, zuul_branch) +
        #              "========================================================================================\n")
        #     exit(1)

        resource_pool = ResourcePool()
        while True:
            if pool_type == 'ALL':
                resource = resource_pool.get_resource_randomly('Physical', mode, 'euler')
                if resource == None:
                    resource = resource_pool.get_resource_randomly('ARK', mode, 'euler')
            else:
                resource = resource_pool.get_resource_randomly(pool_type, mode, 'euler')
            if resource != None:
                break
            log.info("%s %s is waiting for resource..." % (zuul_project, zuul_change_ids))
            time.sleep(60)

        resource_pool.change_resource_status(resource.env_id, constant.ResourceStatus.USING)
        gr = Gate_Record.create(project=parameters['ZUUL_PROJECT'], patch=parameters['ZUUL_CHANGE_IDS'],
                                jobname=parameters['JOB_NAME'],
                                start_time=datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
                                type = 'package', branch = parameters['ZUUL_BRANCH'])
        signal.signal(signal.SIGTERM, partial(teminate_handler, resource_pool, resource, gr))
        if resource:
            gr.env_id = resource.env_id
            gr.save()
            res = resource_pool.package_env(resource, mode, build_type, manifest_pre, manifest_name, parameters['ZUUL_PROJECT'],
                             parameters['ZUUL_CHANGE_IDS'], parameters['JOB_NAME'], parameters['ZUUL_BRANCH'],
                                   parameters['BUILD_TAG'], parameters['ZUUL_CHANGES'], gr)
            exit(res)
        else:
            log.info("No available resource.")
            gr.end_time = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
            gr.result = 'failed'
            gr.env_id = 'no resource'
            gr.save()
            exit(1)

    @cliutils.args("--mode", dest="mode", type=str,
                   required=True, help="type of resource")
    @cliutils.args("--pool-type", dest="pool_type", type=str,
                   required=True, help="type of resource pool")
    @cliutils.args("--zuul-project", dest="zuul_project", type=str,
                   required=False, help="Zuul project parameter")
    @cliutils.args("--zuul-change-ids", dest="zuul_change_ids", type=str,
                   required=False, help="Zuul change ids")
    @cliutils.args("--job-name", dest="job_name", type=str,
                   required=False, help="Zuul Job Name")
    @cliutils.args("--zuul-branch", dest="zuul_branch", type=str,
                   required=False, help="Zuul Branch")
    @cliutils.args("--run-tempest", dest="run_tempest", type=str,
                   required=False, help="Run tempest")
    def install(self, papi, pool_type, mode,
                zuul_project=None, zuul_change_ids=None, job_name=None, zuul_branch='master', run_tempest=None):

        parameters = {"ZUUL_PROJECT": zuul_project,
                      "ZUUL_CHANGE_IDS": zuul_change_ids,
                      "JOB_NAME": job_name,
                      "ZUUL_BRANCH": zuul_branch}

        # add to queue
        # r.lpush('phantasos_install', zuul_change_ids)

        # signal.signal(signal.SIGTERM, partial(get_resource_exit_handler, r, 'phantasos_install', zuul_change_ids))

        resource_pool = ResourcePool()
        while True:
            if pool_type == 'ALL':
                resource = resource_pool.get_resource_randomly('Physical', mode, 'bare')
                if resource == None:
                    resource = resource_pool.get_resource_randomly('ARK', mode, 'bare')
            else:
                resource = resource_pool.get_resource_randomly(pool_type, mode, 'bare')
            if resource != None:
                break
            log.info("%s %s is waiting for resource..." % (zuul_project, zuul_change_ids))
            time.sleep(60)

        resource_pool.change_resource_status(resource.env_id, constant.ResourceStatus.USING)
        gr = Gate_Record.create(project=parameters['ZUUL_PROJECT'], patch=parameters['ZUUL_CHANGE_IDS'],
                                jobname=parameters['JOB_NAME'],
                                start_time=datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
                                type='install', branch = parameters['ZUUL_BRANCH'])
        signal.signal(signal.SIGTERM, partial(teminate_handler, resource_pool, resource, gr))
        if resource:
            gr.env_id = resource.env_id
            gr.save()
            res = resource_pool.install_env(resource, mode, parameters['ZUUL_PROJECT'],
                             parameters['ZUUL_CHANGE_IDS'], parameters['JOB_NAME'], run_tempest, gr)
            exit(res)
        else:
            log.info("No available resource.")
            gr.end_time = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
            gr.result = 'failed'
            gr.env_id = 'no resource'
            gr.save()
            exit(1)

    @cliutils.args("--mode", dest="mode", type=str,
                   required=True, help="type of resource")
    @cliutils.args("--pool-type", dest="pool_type", type=str,
                   required=True, help="type of resource pool")
    @cliutils.args("--to-rollback", dest="to_rollback", type=str,
                   required=False, help="support to rollback")
    @cliutils.args("--package-name", dest="package_name", type=str,
                   required=True, help="Zuul package parameter")
    @cliutils.args("--zuul-project", dest="zuul_project", type=str,
                   required=False, help="Zuul project parameter")
    @cliutils.args("--zuul-change-ids", dest="zuul_change_ids", type=str,
                   required=False, help="Zuul change ids")
    @cliutils.args("--job-name", dest="job_name", type=str,
                   required=False, help="Zuul Job Name")
    @cliutils.args("--zuul-branch", dest="zuul_branch", type=str,
                   required=False, help="Zuul Branch")
    def upgrade(self, papi, pool_type, mode, package_name,
                zuul_project=None, zuul_change_ids=None, job_name=None, zuul_branch='master', to_rollback='False'):

        parameters = {"ZUUL_PROJECT": zuul_project,
                      "ZUUL_CHANGE_IDS": zuul_change_ids,
                      "JOB_NAME": job_name,
                      "ZUUL_BRANCH": zuul_branch}

        for k, v in parameters.items():
            if not v:
                parameters[k] = os.getenv(k, None)
            if not parameters[k]:
                log.info("%s, value is None" % str(k))
                exit(1)

        # add to queue
        # r.lpush('phantasos_upgrade', zuul_change_ids)

        # signal.signal(signal.SIGTERM, partial(get_resource_exit_handler, r, 'phantasos_upgrade', zuul_change_ids))

        resource_pool = ResourcePool()
        while True:
            if pool_type == 'ALL':
                resource = resource_pool.get_resource_randomly('Physical', mode, 'installed')
                if resource == None:
                    resource = resource_pool.get_resource_randomly('ARK', mode, 'installed')
            else:
                resource = resource_pool.get_resource_randomly(pool_type, mode, 'installed')
            if resource != None:
                break
            log.info("%s %s is waiting for resource..." % (zuul_project, zuul_change_ids))
            time.sleep(60)

        resource_pool.change_resource_status(resource.env_id, constant.ResourceStatus.USING)
        gr = Gate_Record.create(project=parameters['ZUUL_PROJECT'], patch=parameters['ZUUL_CHANGE_IDS'],
                                jobname=parameters['JOB_NAME'],
                                start_time=datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
                                type='upgrade', branch = parameters['ZUUL_BRANCH'])
        signal.signal(signal.SIGTERM, partial(teminate_handler, resource_pool, resource, gr))
        if resource:
            gr.env_id = resource.env_id
            gr.save()
            res = resource_pool.upgrade_env(resource, mode, parameters['ZUUL_PROJECT'],
                             parameters['ZUUL_CHANGE_IDS'],
                             package_name, parameters['JOB_NAME'], gr, to_rollback)
            exit(res)
        else:
            log.info("No available resource.")
            gr.end_time = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
            gr.result = 'failed'
            gr.env_id = 'no resource'
            gr.save()
            exit(1)

    @cliutils.args("--pool-type", dest="pool_type", type=str,
                   required=True, help="type of resource pool")
    @cliutils.args("--resource-id", dest="resource_id", type=str,
                   required=True, help="id of resource")
    def delete(self, papi, pool_type, resource_id):
        pool = self._get_object_from_class(pool_type)
        resouce = pool.get_resource_by_id(resource_id)
        if resouce:
            pool.release_and_delete(resource_id)
        else:
            log.info("%s is not exist." % resource_id)
            exit(1)