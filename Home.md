Welcome to the DeepSea wiki!
# NFS-Ganesha #
[NFS-Ganesha](https://github.com/nfs-ganesha/nfs-ganesha/) is a user-mode file server for NFS (v3, 4.0, 4.1, 4.1 pNFS, 4.2). It supports various File System Abstraction Layers (FSAL).Deepsea supports deployment of NFS-Ganesha for Ceph and RGW FSAL. 

## Prerequisite ##
* NFS-Ganesha version 2.5-dev7 or higher.
* An active mds or rgw in ceph cluster.
  
## Available Role ##
Deepsea provides a default “ganesha” role.
Its possible to create your own [custom roles](#Custom roles#) for more flexibility.

## Configuration file ##
NFS-Ganesha requires a (configuration file)[https://github.com/nfs-ganesha/nfs-ganesha/wiki/Configurationfile] It contains at the least a Export and FSAL Block. 

Deepsea provides a default ganesha configuration file, /srv/salt/ceph/ganesha/files/ganesha.conf.j2. 
This supports both Ceph and RGW FSAL. The conf file is populated with proper ganesha keyrings at deployment time. 
Users can either modify the given ganesha.conf.j2 file or add {{[custom_role]#Custom roles#)}}.conf.j2 file. 

## Keyrings ##
NFS-Ganesha requires keyring to authenticate with libcephfs and librgw. 
The default ganesha keyring file at /srv/salt/ceph/ganesha/files/ganesha.j2.
Users can either modify existing keyring or add {{[custom_role]#Custom roles#)}}.j2. 

## Custom roles ###
