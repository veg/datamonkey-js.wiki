![datamonkey_logo](https://www.datamonkey.org/assets/img/header-logo.svg)

API Status Checking Methods
=========
Available Methods
-------------
- [[Get Job Status|https://github.com/kjlevitz/datamonkey-js/wiki/API-Status#get-job-status]]

- [[Get API Key Status|https://github.com/kjlevitz/datamonkey-js/wiki/API-Status#get-api-key-status]]

Get Job Status
------------

- _Request URL: http://dev.datamonkey.org/api/v1/status_

Example Code:

<details><summary>Python</summary>
<p>

```python
import requests
URL = 'http://datamonkey.org/api/v1/status'
BODY = { 'method': 'FEL', 'id': '5ef23c1f38c6edc2a03d2b10'}
req = requests.get(URL, json = BODY)
data = req.json()
print(data)
```

</p>
</details>

<details><summary>Javascript</summary>
<p>

```Javascript
var request = require("request");
request(
    {
        method: 'GET',
        uri: 'http://datamonkey.org/api/v1/status',
        json: true,
        body: {method: "FEL", id: "5ef23c1f38c6edc2a03d2b10"}
    }, function (err, res, body) {
        if(err){console.error('error:', err)};
        console.log('statusCode:', res && res.statusCode);
        console.log('body:', body);
});
```

</p>
</details>

API format:
```
Method: GET
Body: JSON
Response: JSON
```


Example Body:
```
{
  "method": "FEL",
  "id": "5ef23c1f38c6edc2a03d2b10"
}
```

Example Reply:
```
{
    "completion": "2020-06-23T17:30:12.000Z",
    "id": "5ef23c1f38c6edc2a03d2b10",
    "status": "completed",
    "url": "datamonkey.org/FEL/5ef23c1f38c6edc2a03d2b10"
}
```

Get API Key Status
------------

- _Request URL: http://dev.datamonkey.org/api/v1/keyinfo_

Example Code:

<details><summary>Python</summary>
<p>

```python
import requests
URL = 'http://datamonkey.org/api/v1/keyInfo'
BODY = {'api_key': 'Your API Key'}
req = requests.post(URL, json = BODY)
data = req.json()
print(data)
```

</p>
</details>

<details><summary>Javascript</summary>
<p>

```Javascript
var request = require("request");
request(
    {
        method: 'POST',
        uri: 'http://datamonkey.org/api/v1/keyInfo',
        json: true,
        body: {api_key: "Your API Key"}
    }, function (err, res, body) {
        if(err){console.error('error:', err)};
        console.log('statusCode:', res && res.statusCode);
        console.log('body:', body);
});
```

</p>
</details>

API format:

```
Method: POST
Body: JSON
Response: JSON
```

Example Body:
```
{
  "api_id": "Your API Key"
}
```

Example Reply:
```
{
    "_id": "Your API Key",
    "__v": 3,
    "associated_job_ids": [
        "datamonkey.org/FEL/5f0f0d95ba5dd5a981b52fbb",
        "datamonkey.org/FEL/5f0f0da7ba5dd5a981b52fd3",
        "datamonkey.org/FEL/5f0f0da8ba5dd5a981b52feb"
    ],
    "job_remaining": 97,
    "job_request_made": 3,
    "job_request_limit": 100,
    "expires": "2020-08-04T14:03:26.431Z",
    "created": "2020-07-15T14:04:16.881Z"
}
```