    def refresh(self):
        """
        refresh pool_file in time and get a new environment if there were an environment deleted
        """
        resources = Resource.select().join(Pool).where(Resource.status == constant.ResourceStatus.USED,
                                                       Resource.mode == "PUB")
        for resource in resources:
            env_id = resource.env_id
            resource_type = resource.type
            mode = resource.mode
            if resource.pool.name == 'ARK':
                if resource_type == constant.ResourceType.BARE:
                    bare_resource = threading.Thread(target=self.reinstall_bare_resource,
                                                     name="bare_resource_reinstall", args=(env_id,))
                    bare_resource.start()
                elif resource_type == constant.ResourceType.INSTALLED:
                    install_resource = threading.Thread(target=self.reinstall_installed_resource,
                                                        name="installed_resource_reinstall", args=(env_id, mode,))
                    install_resource.start()
                elif resource_type == constant.ResourceType.EULER:
                    package_resource = threading.Thread(target=self.clear_euler_resource,
                                                        name="package_resource_clear", args=(env_id, resource,))
                    package_resource.start()
            elif resource.pool.name == 'Physical':
                resource_type = resource.type
                if resource_type == constant.ResourceType.BARE:
                    pass
                elif resource_type == constant.ResourceType.INSTALLED:
                    install_resource = threading.Thread(target=self.revert_snapshot_env, args=(resource,))
                    install_resource.start()

        time.sleep(30)

        # retry to clear resource
        last_time = (datetime.datetime.now() - datetime.timedelta(minutes=180)).strftime("%Y-%m-%d %H:%M")
        remain_resources = Resource.select().join(Pool).where(((Resource.status == constant.ResourceStatus.CLEARING) |
                                                               (Resource.status == constant.ResourceStatus.CREATING) |
                                                               (Resource.status == constant.ResourceStatus.SNAPSHOTING)),
                                                              Resource.mode == 'PUB',
                                                              Resource.update_time < last_time)

        for resource in remain_resources:
            self.change_resource_status(resource.env_id, constant.ResourceStatus.USED)

        time.sleep(30)

        # retry to using resource
        last_time = (datetime.datetime.now() - datetime.timedelta(minutes=360)).strftime("%Y-%m-%d %H:%M")
        remain_resources = Resource.select().join(Pool).where(Resource.status == constant.ResourceStatus.USING,
                                                              Resource.mode == 'PUB',
                                                              Resource.update_time < last_time)

        for resource in remain_resources:
            self.change_resource_status(resource.env_id, constant.ResourceStatus.USED)

        time.sleep(30)    
    def get_resource_randomly(self, pool_name, mode, resource_type):
        resource = Resource.select().join(Pool).where(Pool.name == pool_name,
                                                      Resource.status == constant.ResourceStatus.AVAILABLE,
                                                      Resource.mode == mode,
                                                      Resource.type == resource_type).order_by(fn.Rand()).limit(1)
        try:
            return resource[0]
        except:
            return None