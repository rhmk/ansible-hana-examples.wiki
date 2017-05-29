# Welcome to the ansible-hana-sysprep wiki!
The current release of ansible-hana-sysprep has evolved into a more complex setup.
Therefore the current README file is not sufficient any more.

## What is ansible-hana-sysprep
This collection of playbooks should help to verify and setup your environment with SAP HANA databases in an automated fashion. 
The following playbooks are part of this ansible collection:
    - rhel-register - register your system against Satellite 6 or RHN and subscribe to the correct channels
    - hana-host
    - preconfigure 
    - deployment
    - hsr

Possible deployment options of SAP HANA covered by this collection:


### hana scale-up
- one instance
- multi instance installation (not multi-container)
- hana scale-up system-replication (one and multiinstance)
### hana scale-out
- one instance
- multi instance installation (not multi-container)
- hana scale-out system-replication (one and multiinstance)

The following figure illustrates the intended workflow:
![<< Workflow Picture missing >>](https://raw.githubusercontent.com/rhmk/ansible-hana-sysprep/master/docs/hana_deployment_v5.png)

## Howto configure the variable files

This section describes all usable variables to steer the ansible playbooks. See further examples in the exmples subdirectory:

- `hana_installdir`: Installation directory of SAP HANA (e.g. `/install/shared/hana_inst/51051151/`). The playbook expects unpack installation tree here.
- `hostname`: system hostname, needed for internal tests for Scale-Out and SAP Host Agent, and for multihomed systems.
- `hana_pw_hostagent_ssl`: Password for SAP Host Agent
- `id_user_sapadm`: System user ID for Linux user sapadm
- `id_group_shm`: System Group ID for <sid>shm 
- `id_group_sapsys`:  System group ID for Linux group sapsys 
- `pw_user_sapadm_clear`: Password for Linux system user sapadm in clear text

For parallel (not multi-container) instance installation the following dictionary needs to be configured for each member of the scaleout cluster. Look in the examples folder for details.


    instances:
     _sid_:                                                        # HANA SID
       id_user_sidadm: "_numeric_id_"                              # sidadm UID
       pw_user_sidadm: "_cleartext_password_"                      # SIDadm password
       # The following parameters are identical to the HANA deployment file
       hana_components: "client,server"                            # HANA components to install
       hana_system_type: "Master"                                  # HANA System type
       id_group_shm: "_numeric_id_"                                # SHM GID
       hana_sid_small: hxe                                         # SID in small CAPS (NOTE: redundant info)
       hana_addhosts: additional_hostnames                         # list of hosts for Scale-Out deployments
       hana_instance_hostname: _local_hostname_                    # name of host
       addhosts: additional_hostnames                              # redundant info (will be replaced)
       hana_sid: _SID_                                             # redundant info (can be replaced)
       hana_instance_number: 90                                    # HANA instance number
       hana_system_usage: custom                                   # System Usage ( Default: custom; Valid values: production | test | development | custom )  
       hana_pw_system_user_clear: "_cleartext_password_"           # Database User (SYSTEM) Password 

If you want to install HANA System Replication (HSR) your configuration should look like the following example. on top of your HANA installation, the variable declaration needs to add the following dictionary to your  variables configuration. 
The first one is the primary side, the second the secondary side. Three parameters need to be different for each server in System replication:
- hsr_type_remote_host
- hsr_name
- hana_instance_hostname

The following dictionary needs to be defined for system replication:

     hsr:
       _sid_:                                   # SID for deployment
         hana_instance_hostname: primary_host   # Instance Hostname for Initial Configuration (Only used on configure System)
         hana_sid: SID                          # HANA SID (Capital letters, redundant)
         hana_sid_small: sid                    # HANA SID (lower, redundant)
         hana_instance_number: 90               # HANA instance Number
         hana_pw_system_user_clear: _password_  # System User Password needed for Configuration of HANA System Replication
         hsr_name: _freetext_                     # HSR Name used for unique Systemname in HANA System Replication       
         hsr_type: PRIMARY                      # Old Type for definition Type (PRIMARY, SECONDARY) (unsued)   
         hsr_configure: yes                     # Should HSR be configured (unsued)
         hsr_type_remote_host: _secondary_host_ # Remote Host for HANA System Replication 
         hsr_operation_mode: logreplay          # HSR Operation Mode        
         hsr_replicationmode: sync              # HSR Replication Mode
         hsr_backup_directory: /hana/shared/{{SID}}/HDB{{hana_instance_number}}/backup/data  # HSR Backup Directory is needed to configure initial HANA System Replication 

