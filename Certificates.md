openssl req  -nodes -new -x509  -keyout server.key -out server.cert -subj "/C=UA/L=Kyiv/ST=Kyiv/O=ExampleOrganization/OU=ExampleOrganizationDepartment/CN=ExampleOrganizationClient/emailAddress=info@example.com"



##Generating 
<pre><code>
export NSS_HASH_ALG_SUPPORT=+MD5
export OPENSSL_ENABLE_MD5_VERIFY=1

vim /usr/lib/systemd/system/NetworkManager.service
[Service]
Environment="OPENSSL_ENABLE_MD5_VERIFY=1 NSS_HASH_ALG_SUPPORT=+MD5"

$ sudo systemctl daemon-reload
$ sudo systemctl restart NetworkManager.service

docker run --rm -v $(pwd)/certs:/certs ehazlett/cert-tool -d /certs -o=local -s localhost -s 127.0.0.1 -s _domain:port_
</code></pre>
##Testing
<pre><code>
openssl s_client -CAfile ca.crt -connect domain:port
docker login _domain:port_
</code></pre>