# Openstack Introduction
```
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