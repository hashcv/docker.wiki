<pre>
###Availability Zones and Host Aggregates
nova aggregate-create ha-igov1 zone-igov1
nova aggregate-create ha-igov2 zone-igov2

nova aggregate-add-host 2 igov1
nova aggregate-add-host 3 igov2.local

openstack availability zone list
nova availability-zone-list
