import datetime
import multiprocessing
import os
import time
import phantasos.common.log as log

import phantasos.constant
from phantasos.task.tephost_upgrade import TepHostCliUpgrade

def teminate_handler(pool, resource, gate_record, sig, frame):

    log.info("job has been killed in env %s" % str(resource.env_id))
    gate_record.end_time = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    end_time = time.strptime(gate_record.end_time, "%Y-%m-%d %H:%M:%S")
    start_time = time.strptime(gate_record.start_time, "%Y-%m-%d %H:%M:%S")
    y, m, d, H, M, S = end_time[0:6]
    dataTimea = datetime.datetime(y, m, d, H, M, S)
    y, m, d, H, M, S = start_time[0:6]
    dataTimeb = datetime.datetime(y, m, d, H, M, S)
    secondsDiff = (dataTimea - dataTimeb).total_seconds()
    minutesDiff = int(round(secondsDiff / 60, 1))
    gate_record.duration = minutesDiff
    gate_record.result = 'abort'
    gate_record.save()

    p = multiprocessing.Process(target=exit_pre, args=(pool, resource))
    p.start()

    os._exit(1)

def exit_pre(pool, resource):
    # reboot
    nodes = resource.nodes
    pxe_ip_list = []
    for i in range(len(nodes)):
        if nodes[i].type == 'pxe':
            pxe_ip_list.append(nodes[i].ip)
            tep_host = TepHostCliUpgrade(nodes[i].ip,
                                         nodes[i].username,
                                         nodes[i].password)
            tep_host.host_reboot()

    # ping host
    res = ping_host(pxe_ip_list)

    # change resource status
    env_id = resource.env_id
    if not res:
        pool.change_resource_status(env_id, phantasos.constant.ResourceStatus.USED)
    else:
        pool.change_resource_status(env_id, phantasos.constant.ResourceStatus.UNAVAILABLE)

    os._exit(1)

def ping_host(host_ip_list):
    host_ip_done = []
    host_ip_doing = []
    for i_retry in range(18):
        time.sleep(5)
        host_ip_doing = [ip for ip in host_ip_list if
                         ip not in host_ip_done]
        for ip in host_ip_doing:
            cmd = 'ping -c 1 %s' % ip
            ret = os.system(cmd)
            if ret == 0:
                log.info("Succeed to ping on host:%s" % ip)
                host_ip_done.append(ip)
        if set(host_ip_done) == set(host_ip_list):
            return 0
    else:
        log.info("Fail to ping in host:%s 90s" % host_ip_doing)
        return 1

# def get_resource_exit_handler(redis, key, zuul_change_ids, sig, frame):
#     log.info("job has been killed in change %s" % zuul_change_ids)
#     redis.lrem(key, zuul_change_ids, 0)
#     os._exit(1)