<pre><code>ssh-keygen
for ip in 10.0.0.1 10.0.0.2 10.0.0.3 10.0.0.4; do ssh-copy-id root@$ip; done
</code></pre>