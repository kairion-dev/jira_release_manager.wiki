# Basic knowledge #
The configuration of the Release Manager is realized by .yaml files. Therefore we use the [config](https://github.com/lorenwest/node-config) library.
The default.yaml serves as the basic configuration which can be extended or replaced by further configs depending on the environment variable.

Let's have a look at the following example.
There are two config files:

'default.yaml':
```yaml
http:
  host: localhost
  port: 3000
```

'production.yaml':
```yaml
http:
  host: my_production_host
```

If no environment variable is set, by default the 'default.yaml' configuration file will be used.
By setting the environment variable to production
`export NODE_ENV=production`
the host will be overriden by the 'production.yaml' property but the port will stay the same. This results in: 'http//:my_production_host:3000'.

# Properties #

This section will explain the available configuration properties step by step.

// TODO add basic configuration file as example

### Host ###
The first block will make the Release Manager available as a web service on your machine.
```yaml
http:
  host: localhost # insert the URI on which the service should be available
  port: 3000 # insert your port
```

### Logging ###

The next block configures the log file locations for the Release Manager and all registered Webhooks.
[Winston](https://github.com/winstonjs/winston) is taking care of the logging.

```yaml
log:
  releasemanager:
    level: 'info' # uses the npm logging levels
    filename: 'jrm.log' # location of the log file for all messages related to the Release Manager
  webhooks:
    level: 'info'
    filename: 'webhooks.log' # location of the log file that stores all messages from running Webhooks
```

### Databases ###

The database files used by NeDB within the Release Manager to store all tags, related tickets and Webhook statistics.
```yaml
databases:
  tags: 'tags'
  tickets: 'tickets'
  webhooks: 'webhooks-data'
```

### Jira ###

The next block is mandatory to get Jira working with the Release Manager.
```yaml
jira:
  issuePrefix:
    regex: '^(X..?-\d+)' # the ticket pattern that should be used at the beginning of each commit message
    develop: 'XD' # the prefix of the ticket pattern in case of develop commits
    quickfix: 'XD-0' # the prefix in case of quickfixes (which are treated separately from develop commits)
  host: 'your_jira.atlassian.net' # URI of Atlassian Jira
  epicsKey: 'customfield_10500'
  newCapKey: 'customfield_13103'
  username: 'your_username'
  password: 'your_password'
```

### Additional Jira properties used by the basic Webhooks ###

In order to use the Jira Webhooks that are provided by the Release Manager by default, you have to add the following additional properties inside the 'jira' block and adjust the ids according to your Jira issues and workflow. If you won't register the Webhooks in the config, just ignore these properties.

There are a few prerequisites to get the basic Jira Webhooks running:

1. Your Jira workflow should have the following states (note: the Jira name doesn't have to match the property name):
  * 'notPlanned' - a ticket is not considered for development yet
  * 'selectedForDevelopment' - a ticket is selected for the next development cycle
  * 'deployed' - a ticket is done and deployed
2. In addition your Jira workflow should have the transitions to 'selectedForDevelopment' and 'deployed'
3. You should know and replace the related ids in the template below

To get the issue ids have a look at https://your_jira.atlassian.net/rest/api/latest/issue/createmeta.  
For further details please visit https://docs.atlassian.com/jira/REST/latest/.  
To learn more about the properties and the Webhooks that make use of them, click [here]().

```yaml
  issueType:
    epic: '5' # id of the epic ticket
    deployment: '10001' # id of the deployment ticket
    codeReview: '10002' # ...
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

### Git ###

This block handles the repositories that should considered by JRM. Each repository is defined within 'git.repositories' and must contain a path and a name property. The 'featurePrefix' property defines the prefix of your feature branches to detect Git Tags properly.

```yaml
git:
  featurePrefix: 'refs/heads/feature/' # uses the git flow prefix for feature branches in this case
  repositories:
    testgit: # temporary generated repository that is necessary to pass the tests!
      path: './tests/data/repositories/testrepo1/.git'
      name: 'testgit'
    your_repo_id: # another repository with the id 'your_repo_id'
      path: 'path_to_your_git'
      name: 'name_displayed_in_jrm'
```

### Webhooks ###

In order to use custom webhooks in JRM they must be registered. In addition, webhooks must extend an abstract webhook class to match a certain structure. Read more about this [here](https://github.com/kairion-dev/jira_release_manager/wiki/Webhooks).

Each entry within 'webhooks' defines a new webhook service which can have multiple webhooks. Take a look at the following example:

```yaml
webhooks:
  jira:
    update-ticket:
      path: '../webhooks/update-ticket'
      params:
        dbName: 'tickets'
  bitbucket:
    create-tag:
      path: '../webhooks/create-tag'
```

We have two webhooks: 'jira' and 'bitbucket'. For each webhook a service endpoint is provided by using the same name. In case of 'jira' the address would be 'http:your_host:port/webhooks/jira' with one webhook registered that is called 'update-ticket'. Each webhook config must have a path where the module can be found that provides the code. In addition the module can consume optional config parameters given by the 'params' property. The database name to access the tickets in the 'update-ticket' webhooks for example is set to 'tickets'. The parameter is provided automatically inside the module and can be accessed by 'this.params.dbName'.