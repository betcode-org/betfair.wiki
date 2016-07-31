# APIClient

>### betfairlightweight.APIClient(username, password, app_key, certs, locale)


### Parameters:
* **username** : Betfair username
* **password** : Betfair password
* **app_key** : Betfair application key
* **certs** : Betfair certificates
* **locale** : Used for identity and api urls

**Returns:** APIClient object

**Return Type:** betfairlightweight.APIClient

### Usage
```python
>>> import betfairlightweight
>>> trading = betfairlightweight.APIClient('username', 'password', app_key='app_key')

<betfairlightweight.apiclient.APIClient at 0x103beecc0>
```

***

## Identity
>### APIClient.login(session)

Sends a login request.

**Parameters:** 
* **session** : (optional) Requests.session

**Returns:** _{'loginStatus': 'SUCCESS', 'sessionToken': 'abcdefrig93489'}_

**Return Type:** json

--

>### APIClient.keep_alive(session)

Sends a keep alive request.

**Parameters:**
* **session** : (optional) Requests.session

**Returns:** _{'status': 'SUCCESS', 'error': '', 'token': 'abcdefrig93489', 'product': 'app_key'}_

**Return Type:** json   

--

>### APIClient.logout(session)

Sends a logout request.

**Parameters:**
* **session** : (optional) Requests.session

**Returns:** _{'status': 'SUCCESS', 'error': '', 'token': 'abcdefrig93489', 'product': 'app_key'}_

**Return Type:** json

***

## Betting

>### APIClient.betting.list_event_types(params, session)

Sends a ?.

**Parameters:**
* **params** : json filter dictionary
* **session** : (optional) Requests.session

**Returns:** ?

**Return Type:** ?   

--

>### APIClient.betting.list_competitions(params, session)

Sends a ?.

**Parameters:**
* **params** : json filter dictionary
* **session** : (optional) Requests.session

**Returns:** ?

**Return Type:** ?   

--

>### APIClient.betting.list_time_ranges(params, session)

Sends a ?.

**Parameters:**
* **params** : json filter dictionary
* **session** : (optional) Requests.session

**Returns:** ?

**Return Type:** ?   

--

>### APIClient.betting.list_events(params, session)

Sends a ?.

**Parameters:**
* **params** : json filter dictionary
* **session** : (optional) Requests.session

**Returns:** ?

**Return Type:** ?   

--

>### APIClient.betting.list_market_types(params, session)

Sends a ?.

**Parameters:**
* **params** : json filter dictionary
* **session** : (optional) Requests.session

**Returns:** ?

**Return Type:** ?   

--

>### APIClient.betting.list_countries(params, session)

Sends a ?.

**Parameters:**
* **params** : json filter dictionary
* **session** : (optional) Requests.session

**Returns:** ?

**Return Type:** ?   

--

>### APIClient.betting.list_venues(params, session)

Sends a ?.

**Parameters:**
* **params** : json filter dictionary
* **session** : (optional) Requests.session

**Returns:** ?

**Return Type:** ?   

--

>### APIClient.betting.list_market_catalogue(params, session)

Sends a ?.

**Parameters:**
* **params** : json filter dictionary
* **session** : (optional) Requests.session

**Returns:** ?

**Return Type:** ?   

--

>### APIClient.betting.list_market_book(params, session)

Sends a ?.

**Parameters:**
* **params** : json filter dictionary
* **session** : (optional) Requests.session

**Returns:** ?

**Return Type:** ?   

--

>### APIClient.betting.list_current_orders(params, session)

Sends a ?.

**Parameters:**
* **params** : json filter dictionary
* **session** : (optional) Requests.session

**Returns:** ?

**Return Type:** ?   

--

>### APIClient.betting.list_cleared_orders(params, session)

Sends a ?.

**Parameters:**
* **params** : json filter dictionary
* **session** : (optional) Requests.session

**Returns:** ?

**Return Type:** ?   

--

>### APIClient.betting.list_market_profit_and_loss(params, session)

Sends a ?.

**Parameters:**
* **params** : json filter dictionary
* **session** : (optional) Requests.session

**Returns:** ?

**Return Type:** ?   

--

>### APIClient.betting.place_orders(params, session)

Sends a ?.

**Parameters:**
* **params** : json filter dictionary
* **session** : (optional) Requests.session

**Returns:** ?

**Return Type:** ?   

--

>### APIClient.betting.cancel_orders(params, session)

Sends a ?.

**Parameters:**
* **params** : json filter dictionary
* **session** : (optional) Requests.session

**Returns:** ?

**Return Type:** ?   

--

>### APIClient.betting.update_orders(params, session)

Sends a ?.

**Parameters:**
* **params** : json filter dictionary
* **session** : (optional) Requests.session

**Returns:** ?

**Return Type:** ?   

--

>### APIClient.betting.replace_orders(params, session)

Sends a ?.

**Parameters:**
* **params** : json filter dictionary
* **session** : (optional) Requests.session

**Returns:** ?

**Return Type:** ?   

--