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

> **TODO** - add parameter to script above to dump anywhere

> **TODO** - add information on the JSON format

Current meta-data of the environment will be in the `envinfo.json` file dropped into the current working directory where you execute these commands.

To dump target meta-data file to dedicated directory, you can pass absoulte or relative directory path.

Examples (`envinfo.sh` is the name of the above shell script):
> `$./envinfo.sh env1`  will place meta-data file into subdirectory of the current working directory

> `$./envinfo.sh /root/env2`  will place meta-data file into `/root/env2` directory
