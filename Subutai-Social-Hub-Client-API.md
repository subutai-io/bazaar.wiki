Hub API
=======

Subutai Social Hub Client API

**Version:** 1.0.0

### /login
---
##### ***POST***
**Summary:** Authenticate

**Description:** The endpoint allows client to authenticate with Hub

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| email | formData | user email used as username when authenticating | Yes | string |
| password | formData | user password | Yes | string |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Client authenticated successfully. Response contains cookie named SUBUTAI_HUB_SESSION that should be present in all subsequent requests! |
| default | Unexpected error | [Error](#error) |

### /environments
---
##### ***GET***
**Summary:** Environments

**Description:** The endpoint returns information about the user environments

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | An array of environments | [ [Environment](#environment) ] |
| default | Unexpected error | [Error](#error) |

##### ***POST***
**Summary:** Create Environment

**Description:** The endpoint allows to create environment

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| createRequest | body | environment creation request describing environment | Yes | [CreateEnvironmentRequest](#createenvironmentrequest) |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 202 | Http ACCEPTED status is returned in case environment creation started successfully |
| default | Unexpected error | [Error](#error) |

##### ***PUT***
**Summary:** Modify Environment

**Description:** The endpoint allows to modify environment: add new containers or remove existing ones

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| modifyRequest | body | environment modification request describing changes in environment | Yes | [ModifyEnvironmentRequest](#modifyenvironmentrequest) |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 202 | Http ACCEPTED status is returned in case environment modification started successfully |
| default | Unexpected error | [Error](#error) |

### /peers/{specifier}
---
##### ***GET***
**Summary:** Peers

**Description:** The endpoint returns information about the user peers

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| specifier | path | Specifies what peers to return. Might be one of&#58; own, shared, favorite, public, all | Yes | string |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | An array of peers | [ [Peer](#peer) ] |
| default | Unexpected error | [Error](#error) |

### /peers/{peer-id}/scope/{peer-scope}
---
##### ***PUT***
**Summary:** Update peer scope

**Description:** The endpoint allows to update scope of peer

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| peer-id | path | id of peer | Yes | string |
| peer-scope | path | scope of peer | Yes | string |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Operation performed successfully |
| default | Unexpected error | [Error](#error) |

### /peers/{peer-id}/name/{peer-name}
---
##### ***PUT***
**Summary:** Update peer name

**Description:** The endpoint allows to update name of peer

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| peer-id | path | id of peer | Yes | string |
| peer-name | path | name of peer | Yes | string |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Operation performed successfully |
| default | Unexpected error | [Error](#error) |

### /environments/{env-id}
---
##### ***DELETE***
**Summary:** Destroy environment

**Description:** The endpoint allows to destroy environment

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| env-id | path | id of environment | Yes | string |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 202 | Http ACCEPTED status is returned in case environment destruction started successfully |
| default | Unexpected error | [Error](#error) |

### /environments/{env-id}/containers/{cont-id}
---
##### ***DELETE***
**Summary:** Destroy container

**Description:** The endpoint allows to destroy container

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| env-id | path | id of environment | Yes | string |
| cont-id | path | id of container | Yes | string |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 202 | Http ACCEPTED status is returned in case container destruction started successfully |
| default | Unexpected error | [Error](#error) |

### /environments/{env-id}/containers/{cont-id}/start
---
##### ***PUT***
**Summary:** Start container

**Description:** The endpoint allows to start container

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| env-id | path | id of environment | Yes | string |
| cont-id | path | id of container | Yes | string |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 202 | Http ACCEPTED status is returned in case operation started successfully |
| default | Unexpected error | [Error](#error) |

### /environments/{env-id}/containers/{cont-id}/stop
---
##### ***PUT***
**Summary:** Stop container

**Description:** The endpoint allows to stop container

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| env-id | path | id of environment | Yes | string |
| cont-id | path | id of container | Yes | string |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 202 | Http ACCEPTED status is returned in case operation started successfully |
| default | Unexpected error | [Error](#error) |

### /environments/{env-id}/ssh-keys
---
##### ***GET***
**Summary:** Environment ssh keys

**Description:** The endpoint returns ssh keys assigned to environment

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| env-id | path | id of environment | Yes | string |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | An array of ssh keys | [ [SshKey](#sshkey) ] |
| default | Unexpected error | [Error](#error) |

### /environments/{env-id}/ssh-keys/add
---
##### ***POST***
**Summary:** Add ssh key

**Description:** The endpoint allows to add ssh key to environment

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| env-id | path | id of environment | Yes | string |
| ssh-key | formData | ssh public key in "ssh-rsa" format | No | string |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Operation performed successfully |
| default | Unexpected error | [Error](#error) |

### /environments/{env-id}/ssh-keys/remove
---
##### ***POST***
**Summary:** Remove ssh key

**Description:** The endpoint allows to remove ssh key from environment

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| env-id | path | id of environment | Yes | string |
| ssh-key | formData | ssh public key in "ssh-rsa" format | No | string |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Operation performed successfully |
| default | Unexpected error | [Error](#error) |

### /peers/{peer-id}/share/{user-id}
---
##### ***PUT***
**Summary:** Share peer

**Description:** The endpoint allows to share peer with user

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| peer-id | path | id of peer | Yes | string |
| user-id | path | id of user | Yes | long |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Operation performed successfully |
| default | Unexpected error | [Error](#error) |

##### ***DELETE***
**Summary:** Unshare peer

**Description:** The endpoint allows to unshare peer with user

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| peer-id | path | id of peer | Yes | string |
| user-id | path | id of user | Yes | long |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Operation performed successfully |
| default | Unexpected error | [Error](#error) |

### /peers/favorite/{peer-id}
---
##### ***PUT***
**Summary:** Add peer to Favorites

**Description:** The endpoint allows to add peer to user's Favorite peers

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| peer-id | path | id of peer | Yes | string |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Operation performed successfully |
| default | Unexpected error | [Error](#error) |

##### ***DELETE***
**Summary:** Remove peer from Favorites

**Description:** The endpoint allows to remove peer from user's Favorite peers

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| peer-id | path | id of peer | Yes | string |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Operation performed successfully |
| default | Unexpected error | [Error](#error) |

### /balance
---
##### ***GET***
**Summary:** Get balance

**Description:** The endpoint returns current balance of user

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | User balance | [Balance](#balance) |
| default | Unexpected error | [Error](#error) |

### /users/{user-id}
---
##### ***GET***
**Summary:** Get user details

**Description:** The endpoint returns details of user

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| user-id | path | id of user | Yes | long |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | User details | [User](#user) |
| default | Unexpected error | [Error](#error) |

### /users/search
---
##### ***GET***
**Summary:** Search user

**Description:** The endpoint returns details of user by its email or name (one of the parameters must be provided)

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| email | query | email of user | No | string |
| name | query | name of user | No | string |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | User details | [User](#user) |
| default | Unexpected error | [Error](#error) |

### /users/{user-id}/peers
---
##### ***GET***
**Summary:** View user peers

**Description:** The endpoint returns peers of user

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| user-id | path | id of user | Yes | long |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | An array of peers | [ [Peer](#peer) ] |
| default | Unexpected error | [Error](#error) |

### /users/{user-id}/organizations
---
##### ***GET***
**Summary:** View user organizations

**Description:** The endpoint returns organizations of user. This endpoint is accessible for admin or user herself!

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| user-id | path | id of user | Yes | long |
| own | query | true to return user own organizations, false to return organizations where user is member | No | boolean |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | An array of organizations | [ [Organization](#organization) ] |
| default | Unexpected error | [Error](#error) |

### /organizations
---
##### ***GET***
**Summary:** View organizations

**Description:** The endpoint returns organizations of current user.

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| own | query | true to return user own organizations, false to return organizations where user is member | No | boolean |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | An array of organizations | [ [Organization](#organization) ] |
| default | Unexpected error | [Error](#error) |

### /domains
---
##### ***GET***
**Summary:** View domains

**Description:** The endpoint returns domains of user

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | An array of domains | [ [Domain](#domain) ] |
| default | Unexpected error | [Error](#error) |

### /domains/{domain}
---
##### ***PUT***
**Summary:** Reserve domain

**Description:** The endpoint allows to reserve domain

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| domain | path | domain e.g. my-domain or sub-domain.my-domain | Yes | string |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Operation performed successfully |
| default | Unexpected error | [Error](#error) |

##### ***DELETE***
**Summary:** Delete domain

**Description:** The endpoint allows to delete domain

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| domain | path | domain e.g. my-domain or sub-domain.my-domain | Yes | string |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Operation performed successfully |
| default | Unexpected error | [Error](#error) |

### /domains/assignments
---
##### ***GET***
**Summary:** View domain assignments

**Description:** The endpoint returns usages of domains in environments

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | An array of domain assignments | [ [DomainAssignment](#domainassignment) ] |
| default | Unexpected error | [Error](#error) |

### /friends
---
##### ***GET***
**Summary:** Get info about friends and friendship requests

**Description:** The endpoint returns information about friends and friendship requests

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Friends info | [FriendsInfo](#friendsinfo) |
| default | Unexpected error | [Error](#error) |

### /friends/{user-id}
---
##### ***DELETE***
**Summary:** Break off friendship

**Description:** The endpoint allows to break off friendship with user

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| user-id | path | id of user | Yes | long |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Operation performed successfully |
| default | Unexpected error | [Error](#error) |

### /friends/{user-id}/request
---
##### ***PUT***
**Summary:** Send friendship request

**Description:** The endpoint allows to send friendship request to user

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| user-id | path | id of user | Yes | long |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Operation performed successfully |
| default | Unexpected error | [Error](#error) |

### /friends/{user-id}/cancel
---
##### ***PUT***
**Summary:** Cancel friendship request

**Description:** The endpoint allows to cancel friendship request to user

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| user-id | path | id of user | Yes | long |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Operation performed successfully |
| default | Unexpected error | [Error](#error) |

### /friends/{user-id}/accept
---
##### ***PUT***
**Summary:** Accept friendship request

**Description:** The endpoint allows to accept friendship request from user

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| user-id | path | id of user | Yes | long |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Operation performed successfully |
| default | Unexpected error | [Error](#error) |

### /friends/{user-id}/reject
---
##### ***PUT***
**Summary:** Reject friendship request

**Description:** The endpoint allows to reject friendship request from user

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| user-id | path | id of user | Yes | long |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Operation performed successfully |
| default | Unexpected error | [Error](#error) |

### Models
---

### Error  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| error | string |  | No |

### Environment  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| environment_id | string | Unique identifier representing a specific environment | No |
| environment_name | string | Name of environment | No |
| environment_status | string | Status of environment | No |
| environment_status_desc | string | Description of environment status | No |
| environment_owner_hub_id | string | Id of environment owner | No |
| environment_owner | string | Name of environment owner | No |
| environment_hash | string | P2P hash of environment | No |
| environment_key | string | P2P key of environment | No |
| environment_ttl | long | TTL of P2P key | No |
| environment_p2p_subnet | string | P2P subnet of environment | No |
| environment_subnet_cidr | string | CIDR used for environment containers' IPs | No |
| environment_vni | long | VNI number of environment | No |
| environment_containers | [ [Container](#container) ] |  | No |

### Container  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| container_id | string | Unique id of container | No |
| container_name | string | Name of container | No |
| container_hostname | string | Hostname of container | No |
| container_ip | string | IP of container | No |
| container_state | string | State of container | No |
| container_size | string | Size of container | No |
| container_peer_id | string | Id of hosting peer | No |
| container_template_id | string | Id of container template | No |
| container_template_name | string | Name of container template | No |
| rh_ip | string | IP of hosting resource host | No |

### Peer  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| peer_id | string | Unique identifier representing a specific peer | No |
| peer_name | string | Name of peer | No |
| peer_ip | string | IP of peer | No |
| peer_status | string | Status of peer | No |
| peer_owner_id | string | Id fo peer owner | No |
| peer_owner_name | string | Name of peer owner | No |
| peer_version | string | Version of peer | No |
| peer_registration_date | date | Registration date of peer | No |
| peer_scope | string | Scope of peer | No |
| resource_hosts | [ [ResourceHost](#resourcehost) ] |  | No |

### ResourceHost  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| rh_id | string | Unique id of Resource host | No |
| rh_name | string | Name of Resource host | No |
| rh_creation_date | date | Creation date of Resource host | No |
| rh_uptime | double | Uptime of Resource host | No |
| rh_p2p_version | string | P2P version of Resource host | No |
| rh_p2p_status | string | P2P status of Resource host | No |
| rh_cpu_model | [CpuModel](#cpumodel) |  | No |
| rh_cpu_data | [CpuData](#cpudata) |  | No |
| rh_memory_model | [MemoryModel](#memorymodel) |  | No |
| rh_memory_data | [MemoryData](#memorydata) |  | No |
| rh_disk_model | [DiskModel](#diskmodel) |  | No |
| rh_disk_data | [DiskData](#diskdata) |  | No |
| rh_net_data | [NetworkData](#networkdata) |  | No |

### NetworkData  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| netIn | double |  | No |
| netOut | double |  | No |

### DiskData  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| total | double |  | No |
| available | double |  | No |

### DiskModel  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| total | double |  | No |

### MemoryData  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| active | double |  | No |
| cached | double |  | No |
| memFree | double |  | No |
| buffers | double |  | No |
| totalRam | double |  | No |
| availableRam | double |  | No |

### MemoryModel  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| total | double |  | No |

### CpuData  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| system | double |  | No |
| idle | double |  | No |
| iowait | double |  | No |
| user | double |  | No |
| nice | double |  | No |
| load | double |  | No |
| used | double |  | No |

### CpuModel  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| frequency | long | CPU frequency | No |
| core | integer | Number of CPU cores | No |
| name | string | Name of CPU model | No |

### CreateEnvironmentRequest  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| environmentName | string | Name of future environment | No |
| exchangeSshKeys | boolean | Indicates whether to exchange ssh keys between environment containers | No |
| registerHosts | boolean | Indicates whether to register container hostnames between environment containers in their /etc/hosts file | No |
| nodes | [ [Node](#node) ] | Future environment containers | No |

### Node  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| hostname | string | Hostname of container | No |
| templateId | string | Id of template to use for container cloning | No |
| templateName | string | Name of template to use for container creation (WILL BE REMOVED IN THE FUTURE!) | No |
| peerId | string | Id of peer where container will be created | No |
| resourceHostId | string | Id of resource host where container will be created | No |
| quota | [ContainerQuota](#containerquota) |  | No |

### ContainerQuota  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| containerSize | string | size of container (selects resource quotas for container and respectively effects pricing) | No |

### ModifyEnvironmentRequest  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| environmentId | string | ID of environment | No |
| add | [ [Node](#node) ] | Containers to add to environment | No |
| remove | [ [RemoveNode](#removenode) ] | Containers to remove from environment | No |

### RemoveNode  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| containerId | string | ID of container to remove | No |

### SshKey  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| name | string | ssh key name taken from ssh key comment | No |
| sshKey | string | SSH public key in "ssh-rsa" format | No |
| userId | long | Id of user that added ssh key | No |
| createDate | dateTime | Date of key addition | No |

### Balance  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| value | double |  | No |

### User  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| id | long | id of user | No |
| name | string | name of user | No |
| fingerprint | string | fingerprint of user public PGP key | No |
| publicKey | string | user public PGP key (PEM) | No |
| email | string | user email used as username | No |
| country | string | country of user | No |

### Organization  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| name | string | name of organization | No |
| description | string |  | No |
| type | string | type of organization | No |
| verified | boolean | indicates if organization is verified by Hub | No |
| registerDate | dateTime | Date when organization was created | No |
| owner | [Member](#member) | Owner of organization | No |
| members | [ [Member](#member) ] | Members of organization | No |

### Member  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| userId | long | id of user | No |
| username | string | name of user | No |
| joindDate | dateTime | Date when user joined organization | No |

### Domain  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| name | string | full domain name e.g. my-domain.hub.net or sub-domain.my-domain.hub.net | No |
| state | string | state of domain | No |

### DomainAssignment  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| environmentSubutaiId | string | id of environment | No |
| environmentName | string | name of environment | No |
| containerSubutaiId | string | id of container | No |
| containerName | string | name of container | No |
| internalPort | long | internal port of container where domain is mapped | No |
| externalPort | long | internal port of resource host where domain is mapped | No |

### FriendsInfo  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| friends | [Friend](#friend) | friends (array of Friends with status FRIEND) | No |
| outgoingRequests | [Friend](#friend) | user initiated friendship requests (array of Friends with status REQUEST) | No |
| incomingRequests | [Friend](#friend) | incoming friendship requests (array of Friends with status REQUEST) | No |

### Friend  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| id | long | user id | No |
| name | string | username | No |
| status | string | status of friendship | No |