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

For parallel (not multi-container) instance installation the following dictionary needs to be configured

´´´
    instances:
      _sid_:
       id_user_sidadm: "30210"
       pw_user_sidadm: "Adm12356"
       hana_pw_system_user_clear: "System123"
       hana_components: "client,server"
       hana_system_type: "Master"
       id_group_shm: "30220"
       hana_sid_small: hxe  _(NOTE: This is still redundant info)_
       hana_addhosts: dc1system02 
       hana_instance_hostname: dc1system01
       addhosts: dc1system01 
       hana_sid: HXE _(NOTE: This is still redundant info)_
       hana_instance_number: 90

    # System Usage:
    # Hana install config file:
    # System Usage ( Default: custom; Valid values: production | test | development | custom )
    # system_usage=
    hana_system_usage: custom
    # Database User (SYSTEM) Password (doubled)
    hana_pw_system_user_clear: System123

    # Same as before when install multiple Instances
    # NOT multiple Container installation!
    a01:
      id_user_sidadm: "20210"
      pw_user_sidadm: "Adm12356"
      hana_pw_system_user_clear: "System123"
      hana_components: "client,server"
      hana_system_type: "Master"
      id_group_shm: "20220"
      hana_sid_small: a01
      hana_addhosts: dc1system02 
      hana_instance_hostname: dc1system01 
      addhosts: dc1system01
      hana_sid: A01
      hana_instance_number: 91
      hana_system_usage: custom
      hana_pw_system_user_clear: System123
´´´
If you want to install HANA System Replication (HSR) your configuration should look like the following example. 

# When install Hana System Replication
# Definition for HSR
# This sould be separatly configured on two sides with two parameter sets
# The first one is the primary side
# The second the secondary Side. 
# Three parameters are different on both sides
# (hsr_type_remote_host, hsr_name, hana_instance_hostname)

´´´
hsr:
  # SID for deployment (not integrated at the moment)
  hxe:
    # Instance Hostname for Initial Configuration (Only used on configure System)
    hana_instance_hostname: dc2system01
    # Upper HANA SID
    hana_sid: HXE
    # Lower HANA SID
    hana_sid_small: hxe
    # HANA instance Number
    hana_instance_number: 90
    # System User Password needed for Configuration of HANA System Replication
    hana_pw_system_user_clear: System123
    # HSR Name used for unique Systemname in HANA System Replication
    # f.e. hdbnsutil -sr_register --name={{ item.value.hsr_name }}
    hsr_name: bludau-1-scaleout1-hxe
    # Old Type for definition Type (PRIMARY, SECONDARY) (unsued)
    hsr_type: PRIMARY 
    # Should HSR be configured (unsued)
    hsr_configure: yes
    # Remote Host for HANA System Replication
    # Should be configured on both Sides
    # prepares a script to change the HSR to another side
    # so it should every time the second side
    hsr_type_remote_host: dc1system02
    # HSR Operation Mode
    hsr_operation_mode: logreplay
    # HSR Replication Mode
    hsr_replicationmode: sync
    # HSR Backup Directory is needed to configure initial HANA System Replication _(REDUNDANT INFO)_
    hsr_backup_directory: /hana/shared/HXE/HDB90/backup/data
  
´´´


## Howto help

