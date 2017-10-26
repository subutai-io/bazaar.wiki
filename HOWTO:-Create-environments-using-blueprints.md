Subutai blueprints can be used to automate environment creation using a simple document in JSON format that describes the environment to be built. Currently, you can use our first version of Environment Blueprint as shown in the example below:
```
{
  "name": "${environmentName}",
  "description": "Test blueprint",
  "nodes": [
    {
      "name": "apache1",
      "template": "apache",
      "peer_group": "US-GROUP",
      "size": "TINY"
    },
    {
      "name": "master2",
      "template": "master",
      "peer_group": "US-GROUP",
      "size": "SMALL"
    },
    {
      "name": "master3",
      "template": "master",
      "peer_group": "US-GROUP",
      "size": "TINY"
    }
  ],
  "peerGroups": [
    {
      "name": "US-GROUP",
      "pricingPref": {
        "maxPrice": "${maxPrice}"
      }
    }
  ]
}
```
## Environment Blueprints

Users can instantly build ready to use environments with Social Blueprints. Blueprints are succinct human-readable descriptions in JSON format outlining:

- the software installed in the environment, 
-its configuration settings, and 
declarative constraints and preferences

This “logical” description guides the automatic construction of cloud environments. The orchestration engine builds an actual, “physical”, environment while searching for available peer resources. The details of an environment’s physical configuration, i.e. topology, emerge in this process while satisfying constraints and preferences for the required resources.

Blueprints are comparable to Amazon’s Cloud Formation files, however, they’re much simpler and more concise since many physical details are omitted. Let computers deal with the tedious nature of all the details. We just need to tell them what we want. 

### Example Blueprint
```
{
	"name": "My first environment",
	"nodes": [{
			"name": "ansible-1",
			"size": "TINY",
			"template": "master",
			"peer_group": "ANSIBLE-GROUP"
		},
		{
			"name": "Tomcat_1",
			"size": "MEDIUM",
			"template": "tomcat",
			"peer_group": "HTTP-GROUP"
		},
		{
			"name": "Apache_1",
			"size": "SMALL",
			"template": "apache",
			"peer_group": "HTTP-GROUP"
		}
	],
	"peerGroups": [{
		"name": "ANSIBLE-GROUP",
		"pricingPref": {
			"maxPrice": "21"
		}
	}, {
		"name": "HTTP-GROUP",
		"maxPeersInGroup": 1,
		"pricingPref": {
			"maxPrice": "21"
		}
	}]
}
```
As you can see, the blueprint consists of the two fields: the "name" and "nodes" fields. The field “name” is used for specifying the name of the resulting environment, and the field “nodes” is the list of containers that you want to create. Each container must be described in detail, which template is used when creating a container, its size and of course the name of the container and belong to the particular peer group. The possible values of the field “size” are TINY, SMALL, MEDIUM, LARGE, HUGE. The size values are predetermined container configurations with fixed parameters on the amount of RAM, the size of their disk, and the allowed usage of CPU. 

### Available container sizes:
|Size|RAM|Disk|CPU|
|---|---|---|---|
TINY|256MiB|4GiB|10%|
|SMALL|512MiB|10GiB|25%|
|MEDIUM|1024MiB|20GiB|50%|
|LARGE|2048MiB|40GiB|75%|
|HUGE|4096MiB|100GiB|100%|

Currently, all our products that works with the environments are able to operate with blueprint files and can automatically create environments using the descriptions of containers. So, in our Subutai product we have implemented REST API for processing blueprint files. On the side of the Hub we implemented integration with GitHub where the user can place blueprints in its repository and with the aid of UI can initiate the process of creation of the environment. At the moment everything is still in development and does not claim to be complete. In the future we are planning to add new structural data, in particular we will add a set of matching conditions that will be used to automatically select peers.

## How does it work?
If we look at the workflow of environment creation without going into the technical details of the implementation, the process of the environment creation looks like following way:

- Creation of a blueprint file describing the characteristics of the future environment;
- Generation of topology of the environment based on the blueprint which describes the distribution of containers among peers;
- Creation of the environment based on the topology.

The distribution of containers among peers must satisfy the conditions described in the blueprint file. The Implementation of the distribution is a most time-consuming part of the automatic environment creation process and should accept many factors such as the workload of the resource host, the ability to provide an adequate bandwidth of network subsystem, the performance of target host, peer proximity and many others.

Total disk amount and RAM required to build are calculated according to container size.

Thus, using blueprints provides us with a simple and fully automated way to build environments.

## Blueprint variables
The blueprints can have variables that can be assigned in the environment build step. The variable format should satisfy the following pattern: “${variable_name}”. To facilitate the environment creation process we can use predefined user variables. To define user variables please use appropriate UI in the user profile.

## Exposing ports
The current implementation supports port mapping for peers which has direct access to the Internet. NATed peers are not supported on blueprint wizard yet but are planned to be supported in the near future.

Let’s see an example blueprint with port mapping below:

[https://github.com/tjamakeev/master3/blob/master/Subutai.json](https://github.com/tjamakeev/master3/blob/master/Subutai.json)

### Example Blueprint with port exposing
```
{
  "name": "${environmentName}",
  "description": "Port expose blueprint example",
  "nodes": [
    {
      "name": "master1",
      "template": "master",
      "peer_group": "US-GROUP",
      "size": "TINY"
    },
    {
      "name": "apache1",
      "template": "apache",
      "peer_group": "US-GROUP",
      "size": "SMALL",
      "expose": [
        {
          "protocol": "https",
          "domain": "www-1.stage-hub.net",
          "port_int": "80",
          "port_ext": "443"
        },
        {
          "protocol": "tcp",
          "domain": "www-1.stage-hub.net",
          "port_int": "22",
          "port_ext": "2222"
        }
      ]
    },
    {
      "name": "master3",
      "template": "master",
      "peer_group": "US-GROUP",
      "size": "TINY"
    }
  ],
  "peerGroups": [
    {
      "name": "US-GROUP",
      "pricingPref": {
        "maxPrice": "${maxPrice}"
      }
    }
  ],
  "sshKey": "ztimur"
}
```

As we can see in above example blueprint, Subutai Hub is able to expose particular container to public access.

To expose container we have to use exposed ports list such as in the example and describe a few exposed ports. 

Currently, supported protocols are HTTP, HTTPS, UDP, TCP.

To successfully build an environment you should have ready to use RESERVED user domains that are used in the exposed ports list.

Selecting peers according to restrictions
Using “peerGroups” property of the blueprint we can manage peers selecttion way to use them later to place our containers. 


### Example of peer group
```
{
  "name": "${environmentName}",
 ...
  "peerGroups": [
    {
      "name": "HTTPD-GROUP",
      “maxPeersInGroup” : 1,
      "pricingPref": {
        "maxPrice": "${maxPrice}"
      }
    }
  ],
…
}
```

The current implementation supports following properties:
- **Name** - a name of peer group
- **pricingPref.maxPrice** - maximum price of the peer based on the requested container sizes
- **maxPeersInGroup** - maximum number of peers in the group

## Configuring the environment

After successful creation of your environment, next step is configuration. For setting up and preparing the environment for launching and further exploitation, Subutai Hub allows you to execute an ansible script. Currently, we have prepared an ansible playbook to configure Apache Cassandra cluster as an example. To launch this ansible playbook we are using predefined special template named as ‘ansible’. So to use this playbook, your environment must contain a container derived from the ansible template.
Of course, you can skip this step. In this case, you just leave configuration property empty.
In the near future, we are planning to allow using user-defined ansible playbooks from public repositories such as GitHub.


### Example of blueprint with configuration section
```
{
 "name": "Task-Management-Application-and-Ansible",
 "description": "Task Management Application",
 "nodes": [
   {
     "name": "master1",
     "template": "master",
     "peer_group": "GROUP1",
     "size": "HUGE"
   },
   {
     "name": "master2",
     "template": "master",
     "peer_group": "GROUP2",
     "size": "HUGE"
   },
   {
     "name": "master3",
     "template": "master",
     "peer_group": "GROUP2",
     "size": "HUGE"
   }
 ],
 "peerGroups": [
   {
     "name": "GROUP1",
     "pricingPref": {
       "maxPrice": "20"
     }
   },
   {
     "name": "GROUP2",
     "pricingPref": {
       "maxPrice": "20"
     }
   }
 ],
 "sshKey": "ztimur",

 "configuration": {
   "playbook": "https://github.com/platium/commands/archive/master.zip",
   "script": "main.yml"
 }
}
```
As you can see, in the example above we have added configuration property to initiate launching of ansible playbook. In this case, Subutai Hub after successful creation of the environment will launch the ansible playbook from the URL specified. The URL is a link to github repo archive download. It will be decompressed and run according to the script parameter which contains the path to the entry point yaml file.

To enable SSH access via SSH keys you can define “sshKey” property. The value of this field should be a name of the SSH key name uploaded by user in the user profile.
