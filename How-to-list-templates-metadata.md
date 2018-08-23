Bazaar provides the following endpoint to list registered templates metadata:

```https://bazaar.subutai.io/rest/v1/cdn/templates```

There are optional parameters that can be used to further filter the result:

* **name** - name of template
* **version** - version of template ( if ```version=latest```, only latest versions are listed, otherwise all )
* **id** - id of template, a concrete template will be listed
* **owner** - Bazaar username of template owner, if missing, templates of **jenkins/subutai** owners are listed

All passed criteria must be met for a template to get included into the result set.
Search is case-insensitive.