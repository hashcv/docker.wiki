<pre>
### Create volume
mkfs.ext4 /dev/xvdb

fstab:
/dev/xvdb       /sybase   ext4    defaults,nofail        0       2
