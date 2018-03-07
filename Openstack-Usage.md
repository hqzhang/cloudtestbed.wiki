# Openstack Introduction
```
Openstack can offer cloud-computing services running on standard hardware.
Compute (Nova)
OpenStack Compute (Nova) is a cloud computing fabric controller, which is the main part of an IaaS system. It is designed to manage and automate pools of computer resources and can work with widely available virtualization technologies, as well as bare metal and high-performance computing (HPC) configurations. KVM, VMware, and Xen are available choices for hypervisor technology (virtual machine monitor), together with Hyper-V and Linux container technology such as LXC.[52][53]

It is written in Python and uses many external libraries such as Eventlet (for concurrent programming), Kombu (for AMQP communication), and SQLAlchemy (for database access).[54] Compute's architecture is designed to scale horizontally on standard hardware with no proprietary hardware or software requirements and provide the ability to integrate with legacy systems and third-party technologies.

Due to its widespread integration into enterprise-level infrastructures, monitoring OpenStack performance in general, and Nova performance in particular, at scale has become an increasingly important issue. Monitoring end-to-end performance requires tracking metrics from Nova, Keystone, Neutron, Cinder, Swift and other services, in addition to monitoring RabbitMQ which is used by OpenStack services for message passing.[55][56] All these services generate their own log files, which, especially in enterprise-level infrastructures, also should be monitored.[57]

Networking (Neutron)
OpenStack Networking (Neutron) is a system for managing networks and IP addresses. OpenStack Networking ensures the network is not a bottleneck or limiting factor in a cloud deployment,[citation needed] and gives users self-service ability, even over network configurations.

OpenStack Networking provides networking models for different applications or user groups. Standard models include flat networks or VLANs that separate servers and traffic. OpenStack Networking manages IP addresses, allowing for dedicated static IP addresses or DHCP. Floating IP addresses let traffic be dynamically rerouted to any resources in the IT infrastructure, so users can redirect traffic during maintenance or in case of a failure.

Users can create their own networks, control traffic, and connect servers and devices to one or more networks. Administrators can use software-defined networking (SDN) technologies like OpenFlow to support high levels of multi-tenancy and massive scale. OpenStack networking provides an extension framework that can deploy and manage additional network services—such as intrusion detection systems (IDS), load balancing, firewalls, and virtual private networks (VPN).

Block storage (Cinder)
OpenStack Block Storage (Cinder) provides persistent block-level storage devices for use with OpenStack compute instances. The block storage system manages the creation, attaching and detaching of the block devices to servers. Block storage volumes are fully integrated into OpenStack Compute and the Dashboard allowing for cloud users to manage their own storage needs. In addition to local Linux server storage, it can use storage platforms including Ceph, CloudByte, Coraid, EMC (ScaleIO, VMAX, VNX and XtremIO), GlusterFS, Hitachi Data Systems, IBM Storage (IBM DS8000, Storwize family, SAN Volume Controller, XIV Storage System, and GPFS), Linux LIO, NetApp, Nexenta, Nimble Storage, Scality, SolidFire, HP (StoreVirtual and 3PAR StoreServ families) and Pure Storage. Block storage is appropriate for performance sensitive scenarios such as database storage, expandable file systems, or providing a server with access to raw block level storage. Snapshot management provides powerful functionality for backing up data stored on block storage volumes. Snapshots can be restored or used to create a new block storage volume.

Identity (Keystone)
OpenStack Identity (Keystone) provides a central directory of users mapped to the OpenStack services they can access. It acts as a common authentication system across the cloud operating system and can integrate with existing backend directory services like LDAP. It supports multiple forms of authentication including standard username and password credentials, token-based systems and AWS-style (i.e. Amazon Web Services) logins. Additionally, the catalog provides a queryable list of all of the services deployed in an OpenStack cloud in a single registry. Users and third-party tools can programmatically determine which resources they can access.

Image (Glance)
OpenStack Image (Glance) provides discovery, registration, and delivery services for disk and server images. Stored images can be used as a template. It can also be used to store and catalog an unlimited number of backups. The Image Service can store disk and server images in a variety of back-ends, including Swift. The Image Service API provides a standard REST interface for querying information about disk images and lets clients stream the images to new servers.

Glance adds many enhancements to existing legacy infrastructures. For example, if integrated with VMware, Glance introduces advanced features to the vSphere family such as vMotion, high availability and dynamic resource scheduling (DRS). vMotion is the live migration of a running VM, from one physical server to another, without service interruption. Thus, it enables a dynamic and automated self-optimizing datacenter, allowing hardware maintenance for the underperforming servers without downtimes.[58][59]

Other OpenStack modules that need to interact with Images, for example Heat, must communicate with the images metadata through Glance. Also, Nova can present information about the images, and configure a variation on an image to produce an instance. However, Glance is the only module that can add, delete, share, or duplicate images.[60]

Object storage (Swift)
OpenStack Object Storage (Swift) is a scalable redundant storage system. Objects and files are written to multiple disk drives spread throughout servers in the data center, with the OpenStack software responsible for ensuring data replication and integrity across the cluster. Storage clusters scale horizontally simply by adding new servers. Should a server or hard drive fail, OpenStack replicates its content from other active nodes to new locations in the cluster. Because OpenStack uses software logic to ensure data replication and distribution across different devices, inexpensive commodity hard drives and servers can be used.

In August 2009, Rackspace started the development of the precursor to OpenStack Object Storage, as a complete replacement for the Cloud Files product. The initial development team consisted of nine developers.[61] SwiftStack, an object storage software company, is currently the leading developer for Swift with significant contributions from HP, Red Hat, NTT, NEC, IBM and more.[62]

Dashboard (Horizon)

Orchestration (Heat)

Workflow (Mistral)

Telemetry (Ceilometer)

Database (Trove)

Elastic map reduce (Sahara)

Bare metal (Ironic)

Messaging (Zaqar)
Shared file system (Manila)
DNS (Designate)
Search (Searchlight)
Key manager (Barbican)
Container orchestration (Magnum)
Root Cause Analysis (Vitrage)
Rule-based alarm actions (Aodh)
```
# Createvm by ShellScript
```
   #parameters
    netname=public-net1
    routername=TestRouter
    externalnet=public-floating-601
    subcidr=192.168.4.0/24
    flavorname=GP2-Xlarge
    imagename=ubuntu-14.04
    keyname=CloudKey2
    servername=MyVM
    FLOATING_IP_START=
    FLOATING_IP_END=
    EXTERNAL_NETWORK_GATEWAY=
    EXTERNAL_NETWORK_CIDR=

   #1) #create nets
      netid=$(neutron net-list|grep $netname|awk '{print $2}')
      netid=$(neutron net-create $netname|grep id|awk '{print $4}')
      echo $netid
      subid=$(neutron subnet-list|grep $netname|awk '{print $2}')
      subid=$(nt subnet-create $netname  $subcidr --name $netname |grep id|awk '{print $4}')
      echo $subid
      portid=$(neutron port-list|grep $netname|awk '{print $2}')
      #portid=$(nt port-create --fixed-ip subnet_id=$subid,ip_address="192.168.4.20" --name=public-net1|grep id |awk '{print $4}')
      portid=$(neutron port-create $netname --name $netname|grep id |awk '{print $4}')
      echo $portid
   
   #2)#create server
      flavorid=$(nova flavor-list|grep $flavorname|awk '{print $2}')
      keypairid=$(nova keypair-list|grep keyname|awk '{print $4}')
      serverid=$(nova list|grep $imagename|awk '{print $2}')
      imageid=$(nova image-list|grep $imagename|awk '{print $2}')

     serverid=$(nova boot --flavor $flavorname --key-name $keyname --image $imageid --nic port-id=$portid $servername|grep id|awk '{print $4}')
     echo $serverid

   #3) create router
     routerid=$neutron router-list|grep $routername|awk '{print $2}')
     routerid=$(neutron router-create TestRouter|grep id|awk '{print $4}')
     neutron router-gateway-set $routername $externalnet
     neutron router-interface-add $routername $netname

   #4) create floating IP
      neutron floatingip-list   //all ips allocated or used
      flipid=$(neutron floatingip-create $externalnet --port-id $portid|grep id|awk '{print $4}')

   # add extra interface
    5) nova --debug interface-attach  --net-id $netid $serverid

   #create external network (optional)
    6)  neutron net-create $exteranlnet --router:external True \
  --provider:physical_network external --provider:network_type flat

    7) neutron subnet-create $externalnet --name $externalnet \
  --allocation-pool start=$FLOATING_IP_START,end=$FLOATING_IP_END \
  --disable-dhcp --gateway $EXTERNAL_NETWORK_GATEWAY $EXTERNAL_NETWORK_CIDR  

    8) neutron subnet-create $externalnet --name $externalnet \
  --allocation-pool start=203.0.113.101,end=203.0.113.200 \
  --disable-dhcp --gateway 203.0.113.1 203.0.113.0/24
```
# Deletevm ShellScript
```
   #delete instance
   1) serverid=(nova list $servername|grep id|awk '{print $2}'

   2) serverid=$(nova delete $servername)

   #delete nets
   3) portid=$(neutron port-list|grep $netname|awk '{print $2}'
      neutron port-delete $portid

   4) subid=$(neutron subnet-list|grep $netname|awk '{print $2}' 
      neutron subnet-delete $subid

   5) netid=$(neutron net-list|grep $netname|awk '{print $2}')
      neutron net-delete $netid
  
   # delete floating IP
   6) flipid=$(neutron floatingip-list|grep $portid|awk '{print $2}'   //all ips allocated or used

   7) flipid=$(neutron floatingip-delete $routerid $netname)

   8) neutron router-gateway-clear $routerid 

   9) neutron router-interface-add $routername $netname

   # delete router
   10) routerid=$neutron router-list|grep $routername|awk '{print $2}')

   11) routerid=$(neutron router-delete $routerid|awk '{print $3}')

   #delete external network (optional)
   12) neutron net-delete $exteranlnet 

   13) neutron subnet-delete $externalnet
```