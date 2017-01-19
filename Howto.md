# How to run mattermost-gitlab-integration

1. create incoming webhooks on mattermost application,

2. pass it to the container runtime as environment variables,

3. then create Webhooks from the github side points to [mattermost-gitlab host].

## Environment variables

MATTERMOST_WEBHOOK_URL :  url to mattermost incoming webhook

## on docker:
```
$ docker run -e MATTERMOST_WEBHOOK_URL=<url> http://registry.centos.org/mattermost/mattermost-gitlab-integration:latest
```
## on OpenShift:
```
$ oc new-app -e MATTERMOST_WEBHOOK_URL=<url> http://registry.centos.org/mattermost/mattermost-gitlab-integration:latest
$ oc expose service mm-gitlab
```