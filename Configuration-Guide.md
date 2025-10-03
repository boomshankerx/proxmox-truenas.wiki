# TrueNAS over iSCSI Native Storage Plugin for Proxmox VE

The storage plugin manages the creation of raw disks as zvol and wires up the iSCSI extent and LUN. 

This guide provides basic setup instructions for beginners. It does not implement security best practice. For security best practice please consult other iSCSI documentation. 

## TrueNAS
### 1. Create Dataset
Create a dataset to store your proxmox disk

<img width="799" height="497" alt="truenas-dataset-edit" src="https://github.com/user-attachments/assets/5cf2b88f-ea17-45f6-b1c7-234d38b98423" />

<img width="1024" height="486" alt="truenas-datasets_1024" src="https://github.com/user-attachments/assets/b0e259f9-a696-4f7d-920d-c7c9ad9989f2" />


### 2. Enable iSCSI
<img width="1024" height="486" alt="truenas-services_1024" src="https://github.com/user-attachments/assets/eef750f6-2ff2-4619-82e4-6e5bae4ab6d0" />


### 3. Configure iSCSI
Before attempting to configure a target, portals and initiators must be configured first. 

<img width="1024" height="486" alt="truenas-shares_1024" src="https://github.com/user-attachments/assets/d4d8ec19-ee80-43dd-a158-9eb513fcbace" />

#### Global Config
Set / Get Base Name (IQN target)

<img width="476" height="539" alt="truenas-global" src="https://github.com/user-attachments/assets/02ec2f96-f38f-49a5-b90e-b210a4de5ce0" />

<img width="1024" height="486" alt="truenas-iscsi_1024" src="https://github.com/user-attachments/assets/17c85058-828f-4586-a0fe-c4bf631a2a52" />

#### Portals
Configure a portal group to listen on 0.0.0.0:3260

<img width="479" height="565" alt="truenas-portals-edit" src="https://github.com/user-attachments/assets/57892d20-0e92-4f26-9f8a-45296fb59966" />

<img width="1024" height="509" alt="truenas-portals_1024" src="https://github.com/user-attachments/assets/f55a0ccd-6b90-471f-b121-d8be4ba68562" />

#### Initiators
Configure an initiator group to Allow All Initiators  
<img width="961" height="249" alt="truenas-initiators-edit" src="https://github.com/user-attachments/assets/62a44e40-212a-4b94-ad19-903e087b46a1" />

<img width="1024" height="509" alt="truenas-initiators_1024" src="https://github.com/user-attachments/assets/2cc5c682-961f-45ba-9186-bf40c979cb21" />


#### Targets
Now create a target. 
Make sure to add an iSCSI Group. Use the Portal Group and Initiator Group you created from the previous steps. You can set Authorized Networks here. No setting allows all networks.

<img width="798" height="707" alt="truenas-target-edit" src="https://github.com/user-attachments/assets/42b06a59-c6de-45aa-a5c7-b016540defc7" />

<img width="1024" height="509" alt="truenas-target-complete_1024" src="https://github.com/user-attachments/assets/fbf9d381-baf1-4cf5-89b5-95e335ca591b" />

### 4. TrueNAS API Key
Create an API Key and store it in a safe place.

<img width="1024" height="509" alt="truenas-apikey_1024" src="https://github.com/user-attachments/assets/ffd7f55d-0f2e-474a-b315-91f65d3e893a" />

<img width="481" height="389" alt="truenas-apikey-edit" src="https://github.com/user-attachments/assets/f14492af-7d14-4e57-a9d8-3388cb37cc4d" />
<img width="552" height="355" alt="truenas-apikey-output" src="https://github.com/user-attachments/assets/524f862a-8c11-4dfe-a9f9-20e2687580bc" />

## Proxmox

New storage can be added by editing storage.cfg or via pvesm

### Pvesm
``` 
pvesm add truenas truenas \
--blocksize 16k \
--pool tank/proxmox \
--portal 10.0.0.1 \
--target iqn.2005-10.org.freenas.ctl:proxmox \
--sparse 1 \
--truenas_apikey <APIKEY> \
--truenas_apiv4_host 10.0.0.1 \
--truenas_use_ssl 1
```

#### Known Bug
The pvesm command will return the following message but the storage will be added correctly and begin to operate. I'm working with proxmox to troubleshoot the error. 

```
400 Result verification failed
config: type check ('object') failed
pvesm add <type> <storage> [OPTIONS]
```

### storage.cfg
``` 
truenas: truenas
    blocksize 16k
    pool tank/proxmox
    portal 10.0.0.1
    sparse 1
    target iqn.2005-10.org.freenas.ctl:proxmox
    truenas_apikey <APIKEY>
    truenas_apiv4_host 10.0.0.1
    truenas_use_ssl 1
```

<img width="1024" height="486" alt="proxmox-summary_1024" src="https://github.com/user-attachments/assets/2100b6f3-9f1c-4c42-aa2f-761b2cd65d3d" />

### Known Issues
Occasionally proxmox experiences a connection issue when first setting up the storage. Restarting services may be required

```
systemctl restart pvedaemon pvestatd
```
