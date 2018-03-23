    def get_resource_randomly(self, pool_name, mode, resource_type):
        resource = Resource.select().join(Pool).where(Pool.name == pool_name,
                                                      Resource.status == constant.ResourceStatus.AVAILABLE,
                                                      Resource.mode == mode,
                                                      Resource.type == resource_type).order_by(fn.Rand()).limit(1)
        try:
            return resource[0]
        except:
            return None