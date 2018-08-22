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
curl -k -X POST "https://10.10.10.1:8443/rest/v1/environments/${IP}/info"
cat /root/env
```

**Note**: The script should be executed in an environment container only.

> **TODO** - add parameter to script above to dump anywhere

> **TODO** - add information on the JSON format

Current meta-data of the environment will be in the `env` file dropped into the current working directory where you execute these commands.

