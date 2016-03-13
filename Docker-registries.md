##Run registry (Distribution)
<br>mkdir /var/lib/registry
<br>Add flag --privileged if root
<br>docker run -d -p 5000:5000 --restart=always --name registry --privileged  -v `pwd`/data:/var/lib/registry   registry:2

## Docker insecure registry
<br>
<br>Ubuntu:
<br>vi /etc/default/docker
<br>DOCKER_OPTS="--insecure-registry ip:5000"
<br>
<br>Centos:
<br>vi /etc/sysconfig/docker
<br>INSECURE_REGISTRY='--insecure-registry ip:18443'