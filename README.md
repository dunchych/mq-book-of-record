## MQ Book of Record Prototype
This repo contains a prototype MQ book of record at `repo` folder.
It was generatded from the output of dmpmqcfg command using the prompt below

PROMPT:
I need to create a "book of record" git repo that represents a state of
MQ queue manager objects configuration.
The structure of the repo is already defined under repo folder with
empty "book of record" yaml files per object type. Lets call them pages.
Only intersted in the following object types:
qmgr
queues
channels
authinfo
chlauth
authreqs
Only intersted in user defined objects, none of MQ system objects, which should be filtered out.
I want to use the MQ REST API schema for these pages, but in YAML not JSON.
There are *result.json files that contain the MQ REST API results for diplay command for all these objects>
These result files were produced from local dummy qmrg only to show the objects schema used by MQ REST.
The real queue managers at the customer dont have REST API enabed yet and I can only get MQSC dump.
The full mqsc dump from my dummy QM1 is in the @qmgr_backup.mqsc
So: use the @qmgr_backup.mqsc as input of QM config, weed out all MQ system objects,
and using *command-result.json files as sources of MQ schema,
create yaml book of record pages in @repo/
Convert pages structure to yaml similar to the sample at the bottom.
Create a special tenant mq-app-id for objects owned by MQ admin team.
Move qmgr, authinfo and chlauth to this tenant.
The QueueManager is a singleton. One QM per 1 yaml page.
Dont use arrays for QueueManager

```
apiVersion: mqaas.example.com/v1alpha1
kind: Queues
metadata:
  name: queues
  labels:
    queueManager: QM1
    tenant: tenant1
  annotations:
    source: mqsc-dump
spec:
  items:
    - queue: DEV.APP.MODEL.QUEUE
      type: QMODEL
      acctq: QMGR
      ...
```
