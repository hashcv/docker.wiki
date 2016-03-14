##Run registry (Distribution)
<pre><code>mkdir /var/lib/registry
Add flag --privileged if root
docker run -d -p 5000:5000 --restart=always --name registry --privileged  -v `pwd`/data:/var/lib/registry   registry:2

docker run -d -p 5000:5000 --restart=always \
  --name registry --privileged \
  -v `pwd`/data:/var/lib/registry \
  -v `pwd`/auth:/auth \
  -e "REGISTRY_AUTH=htpasswd" \
  -e "REGISTRY_AUTH_HTPASSWD_REALM=Registry Realm" \
  -e REGISTRY_AUTH_HTPASSWD_PATH=/auth/htpasswd \
  -v `pwd`/certs:/certs \
  -e REGISTRY_HTTP_TLS_CERTIFICATE=/certs/server.pem \
  -e REGISTRY_HTTP_TLS_KEY=/certs/server-key.pem \
  registry:2
</code></pre>

## Docker insecure registry
Ubuntu:
<pre><code>vi /etc/default/docker
DOCKER_OPTS="--insecure-registry ip:5000"
</code></pre>
Centos:
<pre><code>vi /etc/sysconfig/docker
INSECURE_REGISTRY='--insecure-registry ip:18443'
</code></pre>