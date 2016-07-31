# APIClient

```
betfairlightweight.APIClient(username, password, app_key, certs, locale)
```
### Parameters:
* **username** -- Betfair username
* **password** -- Betfair password
* **app_key** -- Betfair application key
* **certs** -- Betfair certificates
* **locale** -- Used for identity and api urls

### Returns:
* betfairlightweight.APIClient object

### Usage
```python
>>> import betfairlightweight
>>> trading = betfairlightweight.APIClient('username', 'password', app_key='app_key')
<betfairlightweight.apiclient.APIClient at 0x103beecc0>
```

***

### APIClient.login()
Sends a login request

**Parameters:** /

**Returns:** _{'loginStatus': 'SUCCESS', 'sessionToken': 'abcdefrig93489'}_

**Return Type:** json

### APIClient.keep_alive()
Sends a keep alive request

**Parameters:** /

**Returns:** _{'status': 'SUCCESS', 'error': '', 'token': 'abcdefrig93489', 'product': 'app_key'}_

**Return Type:** json

### APIClient.logout()
Sends a logout request

**Parameters:** /

**Returns:** _{'status': 'SUCCESS', 'error': '', 'token': 'abcdefrig93489', 'product': 'app_key'}_

**Return Type:** json