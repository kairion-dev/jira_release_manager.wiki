# Jira Release Manager #

JRM is a tool to simplify the planning and managing of releases. It uses Jira and Git to show connect tickets and code commits. A release is been considered as all tickets between two git tags in this scope. In order to use JRM properly the Git commit messages and Jira tickets should follow a proper format which can be configured. In addition JRM provides a Webhook-Engine and some basic Webhooks, e.g. to update tickets as soon as they are changed in Jira. This engine can be easily extended by additional custom Webhooks.

## Topics ##

* [Get Started](https://github.com/kairion-dev/jira_release_manager/wiki/Get-Started)
* [Jira and Git Prerequisites](https://github.com/kairion-dev/jira_release_manager/wiki/Jira-Git-Prerequisites)
* [Configuration Properties](https://github.com/kairion-dev/jira_release_manager/wiki/Configuration-Properties)
* [Webhooks](https://github.com/kairion-dev/jira_release_manager/wiki/Webhooks)

## Features ##

* Parses repositories and fetches all ticket infos (issue keys needs to be in commit message)
* Shows tags in a web interface and groups by parents and epics
* Provides webhooks to 
* Webhooks

## Open Ideas ##

* Initializing repositories within JRM instead of cloning them manually on the console before starting
* Replace Jade by ReactJS (to make the web interface more sexy)

## Known Issues ##