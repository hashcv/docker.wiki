<pre>
###Availability Zones and Host Aggregates
[Link](https://blog.russellbryant.net/2013/05/21/availability-zones-and-host-aggregates-in-openstack-compute-nova/)
nova aggregate-create ha-igov1 zone-igov1
nova aggregate-create ha-igov2 zone-igov2

nova aggregate-add-host 2 igov1
nova aggregate-add-host 3 igov2.local

openstack availability zone list
nova availability-zone-list


### Cinder volume types
cinder type-create ssd
cinder type-key ssd set volume_backend_name=lvm-ssd

cinder type-create raid10
cinder type-key raid10 set volume_backend_name=lvm-raid10

cinder type-create raid10cached
cinder type-key raid10cached set volume_backend_name=lvm-raid10cached