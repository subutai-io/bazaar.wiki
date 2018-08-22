# Metadata API

Sometimes access to metadata about environments is needed from within scripts running inside containers. This document describes the REST API accessible from any environment container to acquire such information.

## Making API Calls

Obtaining the environment's meta-data requires basic HTTP utilities such as `curl` or other CLI client. So, please make sure that you have `curl` installed in the container(s). 

> In order to install `curl` into a fresh container, please use the following commands: `apt update && apt install -y curl`.

In order to obtain the environment's meta-data, please create a shell script such as:

```bash
#!/bin/bash
#IP=`/sbin/ip -4 -o addr show dev eth0 | awk '{split($4,a,"/");print a[1]}'`
# or
IP=`hostname -i`
curl -k -X POST "https://10.10.10.1:8443/rest/v1/environments/${IP}/info"
cat /root/env
```
and execute it.

**Note**: The script should be executed in the deployed container only.

Current meta-data of the environment should be in `/root/env` file.

Enjoy!
