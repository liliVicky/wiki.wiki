#encoding: utf-8

import json
from peewee import *

db = MySQLDatabase("phantasos", host="10.177.113.88", port=3306, user="root", passwd="cnp200@HW")
db.connect()


class BaseModel(Model):

    class Meta:
        database = db

    def __str__(self):
        r = {}
        for k in self._data.keys():
            try:
                r[k] = str(getattr(self, k))
            except:
                r[k] = json.dumps(getattr(self, k))
        return str(r)


class Gate_Record(BaseModel):
    id = PrimaryKeyField()
    project = CharField()
    patch = CharField()
    jobname = CharField()
    result = CharField()
    start_time = DateTimeField()
    end_time = DateTimeField()
    log_path = CharField()
    env_id = CharField()
    type = CharField()
    duration = IntegerField()
    branch = CharField()

class Pool(BaseModel):
    id = PrimaryKeyField()
    name = CharField()
    create_time = DateTimeField()
    update_time = DateTimeField()

class Resource(BaseModel):
    id=PrimaryKeyField()
    pool = ForeignKeyField(Pool, related_name='resources')
    env_id = CharField()
    type = CharField()
    status = CharField()
    mode = CharField()
    az_num = IntegerField()
    create_time = DateTimeField()
    update_time = DateTimeField()

class Node(BaseModel):
    id = PrimaryKeyField()
    name = CharField()
    server_id = CharField()
    az = CharField()
    type = CharField()
    ip = CharField()
    username = CharField()
    password = CharField()
    create_time = DateTimeField()
    update_time = DateTimeField()
    resource = ForeignKeyField(Resource, related_name='nodes')

class Branch_Whitelist(BaseModel):
    id = PrimaryKeyField()
    branch = CharField()