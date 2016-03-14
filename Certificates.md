##Generating 
<pre><code>
export NSS_HASH_ALG_SUPPORT=+MD5
export OPENSSL_ENABLE_MD5_VERIFY=1

docker run --rm -v $(pwd)/certs:/certs ehazlett/cert-tool -d /certs -o=local -s localhost -s 127.0.0.1 -s _domain:port_
</code></pre>
##Testing
<pre><code>
openssl s_client -CAfile ca.crt -connect domain:port
docker login _domain:port_
</code></pre>