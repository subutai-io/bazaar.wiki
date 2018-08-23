# Metadata API

Sometimes access to metadata about environments is needed from within scripts running inside containers. This document describes the REST API accessible from any environment container to acquire such information.

## Making API Calls

Obtaining the environment's meta-data requires basic HTTP utilities such as `curl` or other CLI client. So, please make sure that you have `curl` installed in the container(s). 

> In order to install `curl` into a fresh container, please use the following commands: `apt update && apt install -y curl`.

The following shell script pulls down the environment's metadata in JSON format:

```bash
#!/bin/bash
#IP=`/sbin/ip -4 -o addr show dev eth0 | awk '{split($4,a,"/");print a[1]}'`
# or
IP=`hostname -i`

if [ -f /root/env ]; then
    rm /root/env
fi

curl -k -X POST "https://10.10.10.1:8443/rest/v1/environments/${IP}/info"

if [ ! -f /root/env ]; then
    echo "Could not obtain environment meta-data"
    exit 1
fi

DIRECTORY=`pwd`

if [ ! -z "$1" ]; then
    if [[ "$1" = /* ]]; then
	DIRECTORY=$1
    else
	DIRECTORY="$DIRECTORY/$1"
    fi
fi

if [ ! -d "$DIRECTORY" ]; then
    $(mkdir -p "$DIRECTORY")
fi

echo "Saving environment meta-data to: $DIRECTORY/envinfo.json"
mv /root/env $DIRECTORY/envinfo.json
```

**Note**: The script should be executed in an environment container only.

Current meta-data of the environment will be in the `envinfo.json` file dropped into the current working directory where you execute these commands.

To dump target meta-data file to the dedicated directory, you can pass absolute or relative directory path.

Examples (`envinfo.sh` is the name of the above shell script):
> `$./envinfo.sh env1`  will place meta-data file into a subdirectory `env1` of the current working directory

> `$./envinfo.sh /root/env2`  will place meta-data file into `/root/env2` directory

## Response Metadata Example

```json
{
  "id": "25078c7b-b828-4185-a455-b96e349e334f",
  "name": "baike1",
  "status": "HEALTHY",
  "containers": [
    {
      "id": "4375C4A33AD9AA8018175007FAD13DACBBD6CD04",
      "environmentId": "25078c7b-b828-4185-a455-b96e349e334f",
      "hostname": "Container-2-94d",
      "ip": "172.24.99.5",
      "templateName": "generic-ansible",
      "templateId": "QmS3apSdNsCkmeWmvDfMNoyQErKNZCUjDBUWFoersC75Qg",
      "type": "TINY",
      "arch": "AMD64",
      "tags": [],
      "peerId": "60783E0C75969E637B3986C7DE8D18D24E5DCEEC",
      "hostId": "58BDC138CB59E6EEA050FA0FC2885E963FAACBCB",
      "local": false,
      "state": "UNKNOWN",
      "rhId": "58BDC138CB59E6EEA050FA0FC2885E963FAACBCB",
      "dataSource": "bazaar",
      "containerName": "Container-2-94d-zuh-2-5"
    },
    {
      "id": "8D9DFABF7D5BDBD405D7C6CCC3A97A575C353131",
      "environmentId": "25078c7b-b828-4185-a455-b96e349e334f",
      "hostname": "Container-1-loY",
      "ip": "172.24.99.3",
      "templateName": "debian-stretch",
      "templateId": "QmZqg836oPxRKaK29q4ZHENWi8TzttYEeWX8qMAvxCH5jk",
      "type": "TINY",
      "arch": "AMD64",
      "tags": [],
      "peerId": "651EEBB336DCCC9D1E5672636A18DAD0FE82740F",
      "hostId": "CDABC045B55305502FBC71627F1C67637AABF4B5",
      "local": true,
      "state": "RUNNING",
      "rhId": "CDABC045B55305502FBC71627F1C67637AABF4B5",
      "quota": {
        "containerSize": "TINY",
        "cpu": "10",
        "ram": "256",
        "disk": "8"
      },
      "dataSource": "bazaar",
      "containerName": "Container-1-loY-d3m-3-3"
    },
    {
      "id": "16720B2A46832932B1368C686CBFA2D70469590C",
      "environmentId": "25078c7b-b828-4185-a455-b96e349e334f",
      "hostname": "Container-3-2aM",
      "ip": "172.24.99.4",
      "templateName": "ubuntu-xenial",
      "templateId": "QmZAmBmv1NmEbzwqBsebSoJRWnNZ2P98W5jt4rUMhHht2W",
      "type": "TINY",
      "arch": "AMD64",
      "tags": [],
      "peerId": "F0F409E87E771D33A0523F240A7699F0580061FF",
      "hostId": "BEC8D5C9F1DF3C733B8462FE7EABBDF2AD76B6B9",
      "local": false,
      "state": "UNKNOWN",
      "rhId": "BEC8D5C9F1DF3C733B8462FE7EABBDF2AD76B6B9",
      "dataSource": "bazaar",
      "containerName": "Container-3-2aM-dc6-2-4"
    }
  ],
  "dataSource": "bazaar",
  "username": "Timur Zhamakeev@166"
}
```

**Note:** Current implementation could not determine the state of the containers placed in the other peers of the environment, so their state `UNKNOWN`. We are working on imporving meta-data API and in the next releases we are going provide more comprehensive API.
  
