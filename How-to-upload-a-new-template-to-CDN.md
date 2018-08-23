To upload a new template to CDN, a template archive together with a CDN token must be used:

```bash
curl -F 'data=@path/to/template/archive' \ 
 -F "token={token}" https://bazaar.subutai.io/rest/v1/cdn/uploadTemplate
```