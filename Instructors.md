## Lab preparation (for instructors)

We have created a set of ansible script to automatically setup the environment for the test. Those scripts are stored on github.  Here is the procedure to setup the lab:

### Host setup
    
* Install  git on your server

`apt-get install git`

* Clone the deployment toolkit

`git clone  https://github.com/uggla/labceph`

* Install the required environment on the lab hosts

* Configure your labhost file.
This is an ansible host file for configuring the host server.

* Execute the script to setup the host server(s)

`cd labceph`

`./prepareHost.sh`

### Virtual machines and Ceph setup

* Execute the script that will deploy the environment

`cd labceph `

`./deploy.sh`

This should install the virtual machines required to run the ceph cluster.

### Verify the installation

* Connect to the ceph admin node (credentials are ceph/ceph):

`ssh ceph@cephadm`

* Check cluster status

`ceph -s`


Start firefox (need a local X server) and connect to the gateway :
root@lab1:~# firefox http://cephgw:7480

You should have something like the following screenshot :

[[ /images/cephgw.png ]]


***