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

## Howto help

