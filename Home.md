## Docker insecure registry
<br>
<br>Ubuntu:
<br>vi /etc/default/docker
<br>DOCKER_OPTS="--insecure-registry ip:5000"
<br>
<br>Centos:
<br>vi /etc/sysconfig/docker
<br>INSECURE_REGISTRY='--insecure-registry ip:18443'