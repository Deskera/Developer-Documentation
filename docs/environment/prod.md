---
id: prod
title: Production Environment
sidebar_label: Production
---

## OAuth

##### Base url: https://oauth.deskera.com/

##### Sample: 
``` 
https://oauth-staging.deskera.xyz/?client_id=cl_pub_1234&scope=write&state=65921&response_type=code
```

## All other API 

##### Base url: https://bifrost-us.deskera.com

##### Sample: 
```
curl --location --request POST 'https://bifrost-us.deskera.com/oauth/token' \
--header 'Authorization: Basic Y2xfcHViXzEyMzQ6Y2xfcHJpdl83NzIz' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--data-urlencode 'grant_type=authorization_code' \
--data-urlencode 'scope=read write' \
--data-urlencode 'code=0P2xhb'
```

## UI Urls

##### https://booksplus.deskera.com/

##### https://crmplus.deskera.com/

##### https://peopleplus.deskera.com/

##### https://go.deskera.com/

