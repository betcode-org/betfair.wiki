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

Sends a event type request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** List of EventTypeResult objects

**Return Type:** resources.EventTypeResult   

--

>### APIClient.betting.list_competitions(params, session)

Sends a competitions request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** List of CompetitionResult objects

**Return Type:** resources.CompetitionResult  

--

>### APIClient.betting.list_time_ranges(params, session)

Sends a time range request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** List of TimeRangeResult objects

**Return Type:** resources.TimeRangeResult 

--

>### APIClient.betting.list_events(params, session)

Sends a event request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** List of EventResult objects

**Return Type:** resources.EventResult  

--

>### APIClient.betting.list_market_types(params, session)

Sends a market type request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** List of MarketTypeResult objects

**Return Type:** resources.MarketTypeResult 

--

>### APIClient.betting.list_countries(params, session)

Sends a countries request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** List of CountryResult objects

**Return Type:** resources.CountryResult  

--

>### APIClient.betting.list_venues(params, session)

Sends a venue request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** List of VenueResult objects

**Return Type:** resources.VenueResult   

--

>### APIClient.betting.list_market_catalogue(params, session)

Sends a market catalogue request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** List of MarketCatalogue objects

**Return Type:** resources.MarketCatalogue    

--

>### APIClient.betting.list_market_book(params, session)

Sends a market book request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** List of MarketBook objects

**Return Type:** resources.MarketBook   

--

>### APIClient.betting.list_current_orders(params, session)

Sends a current orders request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** CurrentOrders object

**Return Type:** resources.CurrentOrders

--

>### APIClient.betting.list_cleared_orders(params, session)

Sends a cleared orders request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** ClearedOrders object

**Return Type:** resources.ClearedOrders  

--

>### APIClient.betting.list_market_profit_and_loss(params, session)

Sends a market profit and loss request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** MarketProfitLoss object

**Return Type:** resources.MarketProfitLoss   

--

>### APIClient.betting.place_orders(params, session)

Sends a place orders request.

**Parameters:**
* **params** : (dict) [request](http://docs.developer.betfair.com/docs/display/1smk3cen4v3lu3yomq5qye0ni/placeOrders)
* **session** : (optional) Requests.session

**Returns:** PlaceOrders object

**Return Type:** resources.PlaceOrders  

--

>### APIClient.betting.cancel_orders(params, session)

Sends a cancel orders request.

**Parameters:**
* **params** : (dict) [request](http://docs.developer.betfair.com/docs/display/1smk3cen4v3lu3yomq5qye0ni/cancelOrders)
* **session** : (optional) Requests.session

**Returns:** CancelOrders object

**Return Type:** resources.CancelOrders   

--

>### APIClient.betting.update_orders(params, session)

Sends a update orders request.

**Parameters:**
* **params** : (dict) [request](http://docs.developer.betfair.com/docs/display/1smk3cen4v3lu3yomq5qye0ni/updateOrders)
* **session** : (optional) Requests.session

**Returns:** UpdateOrders object

**Return Type:** resources.UpdateOrders    

--

>### APIClient.betting.replace_orders(params, session)

Sends a replace orders request.

**Parameters:**
* **params** : (dict) [request](http://docs.developer.betfair.com/docs/display/1smk3cen4v3lu3yomq5qye0ni/replaceOrders)
* **session** : (optional) Requests.session

**Returns:** ReplaceOrders object

**Return Type:** resources.ReplaceOrders

## Account

>### APIClient.account.?(params, session)

Sends a ? request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** List of ? objects

**Return Type:** resources.?   

--

## Navigation
## RaceStatus
## Scores
## Streaming