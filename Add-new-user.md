<pre>
###New user
adduser centos
usermod -aG wheel centos
mkdir /home/centos/.ssh/
chmod 700 /home/centos/.ssh/
touch /home/centos/.ssh/authorized_keys
chmod 600 /home/centos/.ssh/authorized_keys
echo 'ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQC7B9+EsSX0x/I4kdiMY+j7ozsitNSAekCyN5ATYdvbfD+/6cia5LqjkOELPNcb2f1ZwnEAeJ1xBuVTjNjUOef7nD05s1qj9RMcqaW8J7YJqUq74+t8b5XOhNY3YZGWVvDNPVqtc7bhWQ1e/7YQ6u1PmSjsGcFN3POggMhvvisdlNpEAnu2zb1yZdS4a8RVJQGnIfdXBjRWaN5jkwdawJus1HQN2LX3cYYW+Tw08sT6wlgckBqx0sLOzZ4WplmUP4gtjdlnOvKJVTHL/TO/6GkVDdl2ZKfjs32q7XIa6NfZHlMA+DR8kAj2LT7mKix0vJn3GW3CPnOPu4NiHUTp3z8P Admino' > /home/centos/.ssh/authorized_keys
chown -R centos:centos /home/centos/
visudo -f /etc/sudoers