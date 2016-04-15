<pre>
### Create volume
mkfs.ext4 /dev/xvdf

fstab:
/dev/xvdb       /data   ext4    defaults,nofail        0       2

mkdir /data
mount /data