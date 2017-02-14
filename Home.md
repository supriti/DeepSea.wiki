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
Users can either modify the given ganesha.conf.j2 file or add {{[custom_role](#Custom roles#)}}.conf.j2 file. 

## Keyrings ##
NFS-Ganesha requires keyring to authenticate with libcephfs and librgw. 
The default ganesha keyring file at /srv/salt/ceph/ganesha/files/ganesha.j2.
Users can either modify existing keyring or add {{[custom_role](#Custom roles#)}}.j2. 

## Ganesha + RGW FSAL ##
NFS-Ganesha RGW FSAL requires S3 user id, access key and secret access key. 
Refer to rgw.sls.example on how to add these fields. 

Ganesha role requires a corresponding rgw role with userlist to be present at rgw.sls
For custom role, ganesha custom role and rgw custom role must be same. 

## Custom roles ###
To use custom roles
* Define your custom conf file and custom keyring
* Define the custom name in ganesha_configurations 
* To use with rgw, define similar custom name in rgw_configurations in rgw.sls 

### Deploying Ganesha server ##
1. After stage 1, assign ganesha or custom roles in /srv/pillar/ceph/proposal/policy.cfg
2. Run stage 2-4. Ganesha is part of stage 4. 
3. If both mds and rgw roles are running, NFS-Ganesha will export both FSALs.
4. Refer to the table to understand what the end NFS-Ganesha server will contain. 

### Debugging ###
NFS-Ganesha service is started with log file, /etc/sysconfig/ganesha
The log files are written at /var/log/ganesha.log 
By default the log level is set to "NIV_CRIT". 
In case of more verbosity, NIV_DEBUG and NIV_FULL_DEBUG can be used.

Colons can be used to align columns.

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

There must be at least 3 dashes separating each header cell.
The outer pipes (|) are optional, and you don't need to make the 
raw Markdown line up prettily. You can also use inline Markdown.

Markdown | Less | Pretty
--- | --- | ---
*Still* | `renders` | **nicely**
1 | 2 | 3





