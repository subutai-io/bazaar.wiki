To obtain a CDN token from Bazaar, the following steps must be taken:

1. Obtain **token request**: 

    ```curl https://bazaar.subutai.io/rest/v1/cdn/token?fingerprint={fingerprint}```

    passing a fingerprint of user pgp key. The call will return a `token request` string to be used further.

2. Sign token request

    ```echo "{token request}" | gpg --clearsign -u {user}```

3. Obtain **token**:

    ```req=`cat sign` && curl --data-urlencode "request=$req" \
https://bazaar.subutai.io/rest/v1/cdn/token```
    
    where **sign** is file containing _signed_ `token request`.