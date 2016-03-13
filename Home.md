## Docker insecure registry

Ubuntu:
`vi /etc/default/docker`
`DOCKER_OPTS="--insecure-registry ip:5000"`

Centos:
`vi /etc/sysconfig/docker`
`INSECURE_REGISTRY='--insecure-registry ip:18443'`