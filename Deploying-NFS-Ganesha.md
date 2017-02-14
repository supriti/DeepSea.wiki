# NFS-Ganesha #
[NFS-Ganesha](https://github.com/nfs-ganesha/nfs-ganesha/) is a user-mode file server for NFS (v3, 4.0, 4.1, 4.1 pNFS, 4.2). It supports various File System Abstraction Layers (FSAL).Deepsea supports deployment of NFS-Ganesha for Ceph and RGW FSAL. 

## Prerequisite ##
* NFS-Ganesha version 2.5-dev7 or higher.
* An active mds or rgw in ceph cluster.
  
## Available Role ##
Deepsea provides a default “ganesha” role.
Its possible to create your own [custom roles](#custom-roles#) for more flexibility.

## Configuration file ##
NFS-Ganesha requires a (configuration file)[https://github.com/nfs-ganesha/nfs-ganesha/wiki/Configurationfile].
Deepsea provides a default ganesha configuration file, /srv/salt/ceph/ganesha/files/ganesha.conf.j2. 
This supports both Ceph and RGW FSAL. The conf file is populated with proper ganesha keyrings at deployment time. 
Users can either modify the given ganesha.conf.j2 file or add {{[custom_role](.#Custom roles#)}}.conf.j2 file. 

## Keyrings ##
NFS-Ganesha requires proper keyring to authenticate with libcephfs and librgw. 
The default ganesha keyring file is present at /srv/salt/ceph/ganesha/files/ganesha.j2.
Users can either modify existing keyring or add {{[custom_role](#Custom roles#)}}.j2. 

## Ganesha + RGW FSAL ##
NFS-Ganesha RGW FSAL requires S3 user id, access key and secret access key. 
It can be provided in the file /srv/pillar/ceph/rgw.sls. 
Refer to example file: /srv/pillar/ceph/rgw.sls.example. 

## Custom roles ###
To use custom roles
* Define your custom configuration and keyring file.
* Define the custom role name in ganesha_configurations 
* To use with rgw, define similar custom name in rgw_configurations in rgw.sls 

### Deploying Ganesha server ##
1. After stage 1, assign ganesha or custom roles in /srv/pillar/ceph/proposal/policy.cfg
2. Run stage 2-4. Ganesha is part of stage 4. 
3. If both mds and rgw roles are running, NFS-Ganesha will export both FSALs.

### Examples ###
* Demo 
If you are looking just to give ganesha a try, run the default role.
Add users in rgw.sls. That will end up in ganesha.conf 

* NFS-Ganesha serve with CephFS and RGW on different nodes
Define custom role, ganesha_cephfs and ganesha_rgw
add the conf files such that ganesha_cephfs contains only cephfs
add ganesha_rgw contains only rgw. Again sepcify ganesha_configuraitons and rgw_configurations
assign to different nodes the roles 

* Custom RGW and Ganesha roles 
In case you have different set of rgw users and want to run ganesha with different
rgw_configurations:
- silver
- gold

ganesha_configuraitons:
- silver
- gold 

custom roles : silver.conf.j2 and silver.j2 and gold.conf.j2 

### Debugging ###
NFS-Ganesha service is started with log file, /etc/sysconfig/ganesha
The log files are written at /var/log/ganesha.log 
By default the log level is set to "NIV_CRIT". 
In case more verbosity is required, NIV_DEBUG and NIV_FULL_DEBUG can be used.









