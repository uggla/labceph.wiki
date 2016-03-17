## Lab Ceph

### Infrastructure
[[ /images/cephlab.png ]]

### Show the cluster status
* Connect to the cephadm admin node (credentials are ceph/ceph):

`root@labX:~# ssh ceph@cephadm`

* Check Ceph cluster status:

`ceph@cephadm:~$ ceph -s`

     cluster ef6445a1-0c64-4a33-8994-884bb1f9458f
     health HEALTH_OK
     monmap e1: **1 mons** at {cephosd1=192.168.122.20:6789/0}
            election epoch 2, quorum 0 cephosd1
     osdmap e20: **4 osds**: 4 up, 4 in
      pgmap v30: 64 pgs, 1 pools, 0 bytes data, 0 objects
            **20573 MB used**, 17119 MB / **39805 MB avail**
                  64 active+clean


The above command gives the health of your cluster and composition.

Currently our Ceph cluster has 1 monitor and 4 OSD on 2 servers (cephosd1 & cephosd2).

Each osd is 10GB. So our storage cluster available space is 40GB.

However replication is set to 2. That's the reason why 20GB are already in use.

### List osd status and mapping then add new osds

* List osd status and mapping entering :

`ceph@cephadm:~$ ceph osd stat`

     osdmap e36: 4 osds: 4 up, 4 in

`ceph@cephadm:~$ ceph osd dump`

     epoch 113
     fsid 47ef71a5-f910-42be-8f6a-f977e085a53c
     created 2015-07-02 17:10:32.667425
     modified 2015-07-02 18:58:13.560290
     flags
     pool 0 'rbd' replicated size 2 min_size 1 crush_ruleset 0 object_hash rjenkins pg_num 128 pgp_num 128 last_change 56 flags hashpspool stripe_width 0
     pool 1 '.rgw.root' replicated size 2 min_size 1 crush_ruleset 0 object_hash rjenkins pg_num 128 pgp_num 128 last_change 57 owner 18446744073709551615 flags hashpspool stripe_width 0
     pool 2 '.rgw.control' replicated size 2 min_size 1 crush_ruleset 0 object_hash rjenkins pg_num 128 pgp_num 128 last_change 58 owner 18446744073709551615 flags hashpspool stripe_width 0
     pool 3 '.rgw' replicated size 2 min_size 1 crush_ruleset 0 object_hash rjenkins pg_num 128 pgp_num 128 last_change 59 owner 18446744073709551615 flags hashpspool stripe_width 0
     pool 4 '.rgw.gc' replicated size 2 min_size 1 crush_ruleset 0 object_hash rjenkins pg_num 128 pgp_num 128 last_change 60 owner 18446744073709551615 flags hashpspool stripe_width 0
     pool 5 '.users.uid' replicated size 2 min_size 1 crush_ruleset 0 object_hash rjenkins pg_num 128 pgp_num 128 last_change 61 owner 18446744073709551615 flags hashpspool stripe_width 0
     pool 6 'data' replicated size 2 min_size 1 crush_ruleset 0 object_hash rjenkins pg_num 128 pgp_num 128 last_change 102 flags hashpspool stripe_width 0
     max_osd 6
     osd.0 up   in  weight 1 up_from 4 up_thru 112 down_at 0 last_clean_interval [0,0) 192.168.122.20:6800/10438 192.168.122.20:6801/10438 192.168.122.20:6802/10438 192.168.122.20:6803/10438 exists,up 4267a66d-e484-4e75-a325-f716f23ce6c0
     osd.1 up   in  weight 1 up_from 8 up_thru 112 down_at 0 last_clean_interval [0,0) 192.168.122.20:6804/10834 192.168.122.20:6805/10834 192.168.122.20:6806/10834 192.168.122.20:6807/10834 exists,up 1d5a4e24-20ad-423b-8b75-06c0c8ef3d09
     osd.2 up   in  weight 1 up_from 111 up_thru 111 down_at 109 last_clean_interval [13,108) 192.168.122.21:6800/11626 192.168.122.21:6801/11626 192.168.122.21:6804/11626 192.168.122.21:6805/11626 exists,up 1639a5d5-68be-4ae2-a91e-f1b0f414a6a3
     osd.3 up   in  weight 1 up_from 112 up_thru 112 down_at 109 last_clean_interval [18,108) 192.168.122.21:6808/11708 192.168.122.21:6809/11708 192.168.122.21:6810/11708 192.168.122.21:6811/11708 exists,up 769eb2cf-9c7a-4c22-bbd8-229f8484eac2

notes : the pools might not be all there (pool 6 will be installed later in this lab)

2 x osd from node cephosd3 have not been installed.

We are going to add them now.

* Connect to cephosd3 and enter :

`ceph@cephosd3:~$ df`

     Filesystem                   1K-blocks    Used Available Use% Mounted on
     /dev/mapper/cephadm--vg-root   8907816 1481224   6951048  18% /
     none                                 4       0         4   0% /sys/fs/cgroup
     udev                            497644       4    497640   1% /dev
     tmpfs                           101764     416    101348   1% /run
     none                              5120       0      5120   0% /run/lock
     none                            508808       8    508800   1% /run/shm
     none                            102400       0    102400   0% /run/user
     /dev/vda1                       240972   38062    190469  17% /boot
     /dev/vdb                      10190136   23028   9626436   1% /osd/osd1
     /dev/vdc                      10190136   23028   9626436   1% /osd/osd2

2 Filesystems **/osd/osd1** and **/osd/osd2** have been created on top of disk **/dev/vdb** and **/dev/vdc**.

We will add the osds to the cluster.

* Return to cephadm change directory into ~/ceph-cluster and enter :

`ceph@cephadm:~$ cd ceph-cluster`

`ceph-deploy osd prepare cephosd3:/osd/osd1`

`ceph-deploy osd activate cephosd3:/osd/osd1`

`ceph-deploy osd prepare cephosd3:/osd/osd2`

`ceph-deploy osd activate cephosd3:/osd/osd2`

* Check cluster status :

`ceph@cephadm:~/ceph-cluster$ ceph -s`

     cluster 1517094d-138f-4b3b-bcd8-cbc2f88607ac
     health HEALTH_WARN
            clock skew detected on mon.cephosd3
     monmap e3: 3 mons at {cephosd1=192.168.122.20:6789/0,cephosd2=192.168.122.21:6789/0,cephosd3=192.168.122.22:6789/0}
            election epoch 8, quorum 0,1,2 cephosd1,cephosd2,cephosd3
     osdmap e44: **6 osds**: 6 up, 6 in
      pgmap v832: 136 pgs, 10 pools, 1789 bytes data, 52 objects
            **30873 MB used**, 25666 MB / **59707 MB** avail
                 136 active+clean

We have 6 osds now. You can notice that the available space is now 60GB.

Get detailed info on your osd:

`ceph osd df`

`ceph osd metadata 5`
### Update placement group numbers.

Placement group number is set to 8 by default. http://ceph.com/docs/master/rados/operations/placement-groups

We need to increase pgp_num parameters and pg_num parameters to 100 (in our case) on each pool. This is required otherwise Ceph will complain on not enough placement groups.

* Update pgp_num :

`for i in $(ceph osd pool ls); do echo $i; ceph osd pool set $i pgp_num 100; done`

You may get errors like:
`Error EINVAL: specified pgp_num 100 > pg_num 64`

* Update pg_num :

`for i in $(ceph osd pool ls); do echo $i; ceph osd pool set $i pg_num 100; done`


### Monitor status 

* Check monitor status


`ceph@cephadm:~/ceph-cluster$ ceph mon stat`

     e1: 1 mons at {cephosd1=192.168.122.20:6789/0}, election epoch 2, quorum 0 cephosd1

As you can see there is only one monitor in the ceph cluster. In order to be highly available we will need to have at least three monitors. We will add the monitor later on in the lab.

### Create pools

* List pools

`ceph@cephadm:~/ceph-cluster$ ceph osd lspools`

     0 rbd,1 .rgw.root,2 .rgw.control,3 .rgw,4 .rgw.gc,5 .users.uid,6 .users.email,7 .users,8 .users.swift,9 .rgw.buckets.index,

* Add a replicated pool :

`ceph osd pool create data 128 128 replicated`

* Show pool usage :

`ceph@cephadm:~$ ceph df`
     
     GLOBAL:
         SIZE       AVAIL      RAW USED     %RAW USED 
         39805M     17114M       20578M         51.70 
     POOLS:
         NAME             ID     USED     %USED     MAX AVAIL     OBJECTS 
         rbd              0         0         0         8556M           0 
         .rgw.root        1       848         0         8556M           3 
         .rgw.control     2         0         0         8556M           8 
         .rgw             3         0         0         8556M           0 
         .rgw.gc          4         0         0         8556M          32 
         .users.uid       5         0         0         8556M           0 
         data             6      6196k      0.01         8526M           1

* Create a profile to define the erasure coding model you want to use :

`ceph@cephadm:~/ceph-cluster$ ceph osd erasure-code-profile set myprofile k=2 m=1`

* Create an erasure coded pool using that profile :

`ceph@cephadm:~/ceph-cluster$ ceph osd pool create test-erasure-2-1 128 128 erasure myprofile`

     pool 'test-erasure-2-1' created

* View impact on your ceph cluster:

`ceph osd pool ls detail`
 

### Using rados cli

Ceph has a rados cli that will use radoslib to manipulate objects or perform maintenance operations.

Here we will use the rados cli to push an object to our pool data.

* Push a file to a pool and list the pool objects

`sudo rados put nene /boot/vmlinuz-3.16.0-30-generic --pool=data`

`rados -p data ls`

* Get the osd used by the file.

`ceph osd map data nene`

     osdmap e113 pool 'data' (6) object 'nene' -> pg 6.963c555d (6.5d) -> up ([3,1], p3) acting ([3,1], p3)

[3,1] means that our object use the osd 3 and 1. (replication to 2)

* You can now play with rados commands and try to do the same on the erasure coded pool.

`rados -p data df`

`ceph df`

### Using RBD

* Deploy ceph on the client from cephadm.

`ceph-deploy --overwrite-conf install cephclient`

`ceph-deploy --overwrite-conf admin cephclient`

Note, we are deploying a complete set of tool for ceph. This is the hammer method to make it simple.

Usually on the client you will install only the client part of ceph (rbd + module) depending of your distribution.

* Copy the keyring file to allow our client to connect to ceph

`ssh cephclient`

`sudo -s`

`cd /etc/ceph`

` scp ceph@cephadm:/etc/ceph/ceph.client.admin.keyring .`

* Create a rbd block device

`root@cephclient:/etc/ceph# ceph osd lspools`

     0 rbd,1 .rgw.root,2 .rgw.control,3 .rgw,4 .rgw.gc,5 .users.uid,10 data,

`root@cephclient:/etc/ceph# rbd create myimage --size 1000`

`root@cephclient:/etc/ceph# rbd ls -l`

Note that you can create several images if you wish to.

* Map your block device

`rbd map myimage`

We have now a block device file that can be used like any other ones.

* Check partition on newly created device

`root@cephclient:/etc/ceph# fdisk -l /dev/rbd0 `

     .... fdisk stuff .....

* Create a filesystem:

`root@cephclient:/etc/ceph# mkfs.ext4 /dev/rbd0 `

     mke2fs 1.42.9 (4-Feb-2014)
     Filesystem label=
     OS type: Linux
     Block size=4096 (log=2)
     Fragment size=4096 (log=2)
     Stride=1024 blocks, Stripe width=1024 blocks
     64000 inodes, 256000 blocks
     12800 blocks (5.00%) reserved for the super user
     First data block=0
     Maximum filesystem blocks=264241152
     8 block groups
     32768 blocks per group, 32768 fragments per group
     8000 inodes per group
     Superblock backups stored on blocks: 
     	32768, 98304, 163840, 229376
     
     Allocating group tables: done                            
     Writing inode tables: done                            
     Creating journal (4096 blocks): done
     Writing superblocks and filesystem accounting information: done
     
`root@cephclient:/etc/ceph# mkdir /mydata`

`root@cephclient:/etc/ceph# mount /dev/rbd0 /mydata/`

`root@cephclient:/etc/ceph# df -Th`

     Filesystem                    Type     Size  Used Avail Use% Mounted on
     /dev/mapper/cephadm--vg-root  ext4     8.5G  1.4G  6.8G  17% /
     none                          tmpfs    4.0K     0  4.0K   0% /sys/fs/cgroup
     udev                          devtmpfs 486M  4.0K  486M   1% /dev
     tmpfs                         tmpfs    100M  404K   99M   1% /run
     none                          tmpfs    5.0M     0  5.0M   0% /run/lock
     none                          tmpfs    497M   12K  497M   1% /run/shm
     none                          tmpfs    100M     0  100M   0% /run/user
     /dev/vda1                     ext2     236M   38M  186M  17% /boot
     /dev/rbd0                     ext4     969M  1.3M  902M   1% /mydata

Cool isn't it ?


* Thin provisioning !

`root@cephclient:/etc/ceph# ceph df`

     GLOBAL:
         SIZE       AVAIL      RAW USED     %RAW USED 
         59707M     25608M       30931M         51.80 
     POOLS:
         NAME             ID     USED       %USED     MAX AVAIL     OBJECTS 
         rbd              0      36900k      0.06        12793M          16 
         .rgw.root        1         848         0        12793M           3 
         .rgw.control     2           0         0        12793M           8 
         .rgw             3           0         0        12793M           0 
         .rgw.gc          4           0         0        12793M          32 
         .users.uid       5           0         0        12793M           0 
         data             10          0         0        12793M           0 

`root@cephclient:/etc/ceph# cp /boot/initrd.img-3.16.0-30-generic /mydata/`

`root@cephclient:/etc/ceph# ceph df`

     GLOBAL:
         SIZE       AVAIL      RAW USED     %RAW USED 
         59707M     25542M       30996M         51.91 
     POOLS:
         NAME             ID     USED       %USED     MAX AVAIL     OBJECTS 
         rbd              0      63548k      0.10        12750M          22 
         .rgw.root        1         848         0        12750M           3 
         .rgw.control     2           0         0        12750M           8 
         .rgw             3           0         0        12750M           0 
         .rgw.gc          4           0         0        12750M          32 
         .users.uid       5           0         0        12750M           0 
         data             10          0         0        12750M           0 

You can see that ceph is doing thin provisioning, we are presenting a 1GB volume to the client and ceph is using only ~64MB (real data). 

* Disconnect from the client.

### Using Rados gateway with python

* Connect the cephgw (ceph/ceph) and create a user

`root@cephclient:~# ssh ceph@cephgw`

`ceph@cephgw:~$ radosgw-admin user create --uid=johndoe --display-name="John Doe" --email=john@example.com`

`radosgw-admin subuser create --uid=johndoe --subuser=johndoe:swift --access=full`

User part is used for the S3 authentication. The subuser part is used for the swift authentication.

This is the way ceph can handle both "protocols".

* Generate a key for the user

`radosgw-admin key create --uid=johndoe --subuser=johndoe:swift --key-type=swift --gen-secret`

* Check for the "secret_key" value of the user "johndoe:swift", you will need it later on the cephclient

* Disconnect from cephgw and reconnect to cephclient

* Install Python PIP on the client:

`ceph@cephclient:~$ sudo apt-get install python-pip`

* Get swiftclient library on the client using pip in order to have a recent version (if the tool is not installed the name of the package is python-pip)

`sudo pip install python-swiftclient`


* Create a short python script to start a connection and create a container with the following content

`ceph@cephclient:~$ cat swift.py`

     import swiftclient
     user = 'johndoe:swift'
     key = "rVyT98Vsmmnfe1UkXkmEHGO7pBIvrUCPCwufCi1w"
     
     conn = swiftclient.Connection(
             user=user,
             key=key,
             authurl='http://cephgw:7480/auth',
     )
          
     container_name = 'mycontainer'
     conn.put_container(container_name)

Note: replace the key with the one that was printed as "secret_key" for user "johndoe:swift" in the output of radosgw-admin key create [...] above.

Check your result with:

`rados -p .rgw ls`

* Improve your script based on the following snippet

`This creates an object hello.txt from the file named hello.txt that should be created beforehand:`

     with open('hello.txt', 'r') as hello_file:
             conn.put_object(container_name, 'hello.txt',
                                             contents= hello_file.read(),
                                             content_type='text/plain')

`List Owned Containers`
     
     for container in conn.get_account()[1]:
             print container['name']
     
     The output will look something like this:
     
     mahbuckat1
     mahbuckat2
     mahbuckat3
     
`List a Containers Content`
     
     for data in conn.get_container(container_name)[1]:
             print '{0}\t{1}\t{2}'.format(data['name'], data['bytes'], data['last_modified'])
     
     The output will look something like this:
     
     myphoto1.jpg 251262  2011-08-08T21:35:48.000Z
     myphoto2.jpg 262518  2011-08-08T21:38:01.000Z
     
`Retrieve an Object`
     
     obj_tuple = conn.get_object(container_name, 'hello.txt')
     with open('my_hello.txt', 'w') as my_hello:
             my_hello.write(obj_tuple[1])
     
`Delete an Object`
     
     conn.delete_object(container_name, 'hello.txt')
     
`Delete a Container`
     
     Note
     
     The container must be empty! Otherwise the request won’t work!
     
     conn.delete_container(container_name)

* You can also play with radosgw-admin to do the same things as the script (list bucket, list file etc...)

### Remove an osd

* Remove an osd to shrink ceph or simply because of a failure

`ceph osd out 2`

`ssh cephosd3 "sudo stop ceph-osd id=[..]"`

(Check /var/lib/ceph/osd for the correct id — it is the number after "ceph-")

`ceph osd crush remove osd.2`

`ceph auth del osd.2`

`ceph osd rm 2`


### Adding monitors
To ensure redundancy, we are installing a monitor per osd servers (for the lab, in production it is usually running on dedicated servers)

* Check monitor status

`ceph@cephadm:~/ceph-cluster$ ceph mon stat`

     e1: 1 mons at {cephosd1=192.168.122.20:6789/0}, election epoch 2, quorum 0 cephosd1


* Add a 2nd monitor :

`ceph-deploy mon add cephosd2`    (this can take quite a long time).

* Add a 3rd monitor on cephosd3.

* Check monitor status.

`ceph@cephadm:~/ceph-cluster$ ceph mon stat`

      e3: 3 mons at {cephosd1=192.168.122.20:6789/0,cephosd2=192.168.122.21:6789/0,cephosd3=192.168.122.22:6789/0}, election epoch 8, quorum 0,1,2 cephosd1,cephosd2,cephosd3

We have now a odd number of monitors so our cluster is now fully redundant.

Note : Here we are using ceph-deploy to add monitors. Ceph-deploy is a script that wraps ceph  "low level" commands. So this is possible to add a monitor manually and to have more control on the process by using the manual method.




### Crash an osd

Do you really want a training to break a server ?
Just make sure ceph survive the osd failure.

### Modifying the CRUSH map

* Dump the crush map.

`ceph osd getcrushmap -o crushmap.dat`

The crush map is a binary file, it needs to be decompiled.

* Decompile the crush map

`crushtool -d crushmap.dat -o crushmap.dat.txt`

* Show the crush map

`ceph@cephadm:~/ceph-cluster$ cat crushmap.dat.txt`

     # begin crush map
     tunable choose_local_tries 0
     tunable choose_local_fallback_tries 0
     tunable choose_total_tries 50
     tunable chooseleaf_descend_once 1
     tunable straw_calc_version 1
     
     # devices
     device 0 osd.0
     device 1 osd.1
     device 2 osd.2
     device 3 osd.3
     device 4 osd.4
     device 5 osd.5
     
     # types
     type 0 osd
     type 1 host
     type 2 chassis
     type 3 rack
     type 4 row
     type 5 pdu
     type 6 pod
     type 7 room
     type 8 datacenter
     type 9 region
     type 10 root
     
     # buckets
     host cephosd1 {
             id -2           # do not change unnecessarily
             # weight 0.020
             alg straw
             hash 0  # rjenkins1
             item osd.0 weight 0.010
             item osd.1 weight 0.010
     }
     host cephosd2 {
             id -3           # do not change unnecessarily
             # weight 0.020
             alg straw
             hash 0  # rjenkins1
             item osd.2 weight 0.010
             item osd.3 weight 0.010
     }
     host cephosd3 {
             id -4           # do not change unnecessarily
             # weight 0.020
             alg straw
             hash 0  # rjenkins1
             item osd.4 weight 0.010
             item osd.5 weight 0.010
     }
     root default {
             id -1           # do not change unnecessarily
             # weight 0.060
             alg straw
             hash 0  # rjenkins1
             item cephosd1 weight 0.020
             item cephosd2 weight 0.020
             item cephosd3 weight 0.020
     }
     
     # rules
     rule replicated_ruleset {
             ruleset 0
             type replicated
             min_size 1
             max_size 10
             step take default
             step chooseleaf firstn 0 type host
             step emit
     }
     
     # end crush map

* Modify the crush map by adding 2 racks.
    
`ceph@cephadm:~/ceph-cluster$ ceph osd crush add-bucket myrack rack`

     added bucket myrack type rack to crush map

`ceph@cephadm:~/ceph-cluster$ ceph osd crush add-bucket myotherrack rack`

     added bucket myotherrack type rack to crush map

* Dump the crush map :

`ceph@cephadm:~/ceph-cluster$ ceph osd getcrushmap -o crushmap.dat`

      got crush map from osdmap epoch 46

`ceph@cephadm:~/ceph-cluster$ crushtool -d crushmap.dat -o crushmap.dat.txt`

`ceph@cephadm:~/ceph-cluster$ cat crushmap.dat.txt`
    
     # begin crush map
     tunable choose_local_tries 0
     tunable choose_local_fallback_tries 0
     tunable choose_total_tries 50
     tunable chooseleaf_descend_once 1
     tunable straw_calc_version 1
     
     # devices
     device 0 osd.0
     device 1 osd.1
     device 2 osd.2
     device 3 osd.3
     device 4 osd.4
     device 5 osd.5
     
     # types
     type 0 osd
     type 1 host
     type 2 chassis
     type 3 rack
     type 4 row
     type 5 pdu
     type 6 pod
     type 7 room
     type 8 datacenter
     type 9 region
     type 10 root
     
     # buckets
     host cephosd1 {
             id -2           # do not change unnecessarily
             # weight 0.020
             alg straw
             hash 0  # rjenkins1
             item osd.0 weight 0.010
             item osd.1 weight 0.010
     }
     host cephosd2 {
             id -3           # do not change unnecessarily
             # weight 0.020
             alg straw
             hash 0  # rjenkins1
             item osd.2 weight 0.010
             item osd.3 weight 0.010
     }
     host cephosd3 {
             id -4           # do not change unnecessarily
             # weight 0.020
             alg straw
             hash 0  # rjenkins1
             item osd.4 weight 0.010
             item osd.5 weight 0.010
     }
     root default {
             id -1           # do not change unnecessarily
             # weight 0.060
             alg straw
             hash 0  # rjenkins1
             item cephosd1 weight 0.020
             item cephosd2 weight 0.020
             item cephosd3 weight 0.020
     }
     rack myrack {
             id -5           # do not change unnecessarily
             # weight 0.000
             alg straw
             hash 0  # rjenkins1
     }
     rack myotherrack {
             id -6           # do not change unnecessarily
             # weight 0.000
             alg straw
             hash 0  # rjenkins1
     }
     
     # rules
     rule replicated_ruleset {
             ruleset 0
             type replicated
             min_size 1
             max_size 10
             step take default
             step chooseleaf firstn 0 type host
             step emit
     }
     
     # end crush map

* Move rack under root :

`ceph osd crush move myrack root=default`

`ceph osd crush move myotherrack root=default`

* Move host under rack  :
 
`ceph osd crush move cephosd1 rack=myrack`

`ceph osd crush move cephosd2 rack=myrack`

`ceph osd crush move cephosd3 rack=myotherrack`

* Dump your crush map againg and look at the results.

* Another way to edit the crush map.

`crushtool -d crushmap.dat -o crushmap.dat.txt`

`cat crushmap.dat.txt`

`vi crushmap.dat.txt`

* Change the name of your rack as an example.

* Compile the crush map and set it :

`crushtool -c crushmap.dat.txt -o crushmap.dat`


`ceph osd setcrushmap -i crushmap.dat`

   
* Change the failure domain :

Now we want to create another erasure coded pool with a 3+2 scheme. We need to change the failure domain structure for that.

Currently our failure domain is set to host, it means we have 3 failure domains because we have 3 hosts.

We will set it to osd in order to have 6>5 failure domains which is required to create a 3+2 erasure coded pool.

* Change your crush map and change the following lines :

`step chooseleaf indep 0 type host` to  `step chooseleaf indep 0 type osd`
or
`step chooseleaf firstn 0 type host` to  `step chooseleaf firstn 0 type osd`


* Create a profile to define the erasure coding model you want to use :

`ceph@cephadm:~/ceph-cluster$ ceph osd erasure-code-profile set my2ndprofile k=3 m=2`

* Create an erasure coded pool using that profile :

`ceph@cephadm:~/ceph-cluster$ ceph osd pool create test-erasure-3-2 128 128 erasure my2ndprofile`

     pool 'test-erasure-3-2' created

* View impact on your ceph cluster:

`ceph osd pool ls detail`


### Devstack and openstack

We are lacking time to prepare this part.

But there is a link to a really cool documentation written by Sebastien Han providing a mgic stackrc to install ceph as a devstack backend.

http://www.sebastien-han.fr/blog/2013/08/16/best-localrc-for-devstack

Feel free also to look at Sebastien's site, you will find good pieces of informations about openstack and ceph.

* You can try to deploy again a devstack with ceph as backend for swift and glance.