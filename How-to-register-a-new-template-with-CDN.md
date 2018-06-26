To register a new template with CDN, template metadata in JSON together with a CDN token must be used:

```bash
template=`cat template` && \
 curl -d "token={token}&template=$template" https://bazaar.subutai.io/rest/v1/cdn/templates
```
where **template** is file with template JSON, e.g.:
```
{
  "id":"QmdFyfyPAQxYrVGH8VM6PqpXCowvPTCRUVt9qCKPfXJzzz",
  "name":"non-existent",
  "owner":"subutai",
  "version":"1.0.1",
  "parent":"debian-stretch:subutai:0.4.1",
  "md5":"f7ae3f9f73ab5eb147f6380607d8f2c4",
  "size":1,
  "pref-size":"tiny"
}
```

where
* **id** is the hash of file in IPFS
* **md5** is the md5 sum of template
* **size** is the size of template
* **parent** is the full reference to parent consisting of `name:owner:version`
* **pref-size** is the preferred container size: tiny, small, medium, large, huge