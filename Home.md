# Basic knowledge #
The configuration of the Release Manager is realized by .yaml files. Therefore we use the [config](https://github.com/lorenwest/node-config) library.
The default.yaml serves as the basic configuration which can be extended or completely replaced by further configs depending on the environment variable.

// TODO explain further


# Configuration properties #

This section will explain all available configuration properties step by step.

// TODO add basic configuration file as example

The first block will make the Release Manager available as a web service on your machine.
```
#!yaml
http:
  host: localhost # insert the URI on which the service should be available
  port: 3000 # insert your port
```

The next block configures the log file locations for the Release Manager and all registered Webhooks.
[Winston](https://github.com/winstonjs/winston) is taking care of the logging.
```
#!yaml
log:
  releasemanager:
    level: 'info' # uses the npm logging levels
    filename: 'jrm.log' # location of the log file for all messages related to the Release Manager
  webhooks:
    level: 'info'
    filename: 'webhooks.log' # location of the log file that stores all messages from running Webhooks
```

The database files used by NeDB within the Release Manager to store all tags, related tickets and Webhook statistics.
```
#!yaml
databases:
  tags: 'tags'
  tickets: 'tickets'
  webhooks: 'webhooks-data'
```

The next block takes care of all Jira properties.
```
#!yaml
jira:
  issuePrefix:
    regex: '^(X..?-\d+)'
    develop: 'XD'
    quickfix: 'XD-0'
  host: 'your_jira.atlassian.net'
  epicsKey: 'customfield_10500'
  newCapKey: 'customfield_13103'
  username: 'your_username'
  password: 'your_password'
```

In order to use the Jira Webhooks of the basic version of the Release Manager, you also have to add the following properties inside the 'jira' block and adjust the ids to your Jira issues and workflow. If you won't register the Webhooks in the config, just ignore these properties.

https://.atlassian.net/rest/api/latest/issue/createmeta
For further details please have a look at
```
#!yaml
  issueType:
    epic: '5' # id of the epic ticket
    deployment: '10001'
    codeReview: '10002'
    functionalReview: '9'
    roadmapPlanning: '10003'
  status:
    notPlanned: '10301'
    selectedForDevelopment: '10302'
    deployed: '5'
  transition:
    selectedForDevelopment: '100'
    deployed: '101'
```

```
#!yaml

```