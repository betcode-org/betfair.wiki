# APIClient

>### betfairlightweight.APIClient(username, password, app_key, certs, locale)


**Parameters:**
* **username** : Betfair username
* **password** : Betfair password
* **app_key** : Betfair application key
* **certs** : Directory for Betfair certificates, defaults to /certs/ if not provided
* **locale** : Used for identity and api urls, defaults to UK Identity URL and Global exchange API URL
  *  Identity: _UK, spain, italy, romania, w_con, europe_
  *  API: _Global, Australia_

**Returns:** APIClient object

**Return Type:** betfairlightweight.APIClient

### Usage
```python
>>> import betfairlightweight
>>> trading = betfairlightweight.APIClient('username', 'password')

<APIClient [username]>
```

***

## Identity
>### APIClient.login(session)

Sends a login request, session token and login time set if successful.

**Parameters:** 
* **session** : (optional) Requests.session

**Returns:** _{'loginStatus': 'SUCCESS', 'sessionToken': 'abcdefrig93489'}_

**Return Type:** json

### Usage
```python
>>> trading.login()

{'loginStatus': 'SUCCESS',
 'sessionToken': 'wefewfewfefefewfef='}
```

--

>### APIClient.keep_alive(session)

Sends a keep alive request, login time and session token updated if successful.

**Parameters:**
* **session** : (optional) Requests.session

**Returns:** _{'status': 'SUCCESS', 'error': '', 'token': 'abcdefrig93489', 'product': 'app_key'}_

**Return Type:** json   

### Usage
```python
>>> trading.keep_alive()

{'error': '',
 'product': 'app_key',
 'status': 'SUCCESS',
 'token': 'wefewfewfefefewfef='}
```

--

>### APIClient.logout(session)

Sends a logout request, login time and session token set to None.

**Parameters:**
* **session** : (optional) Requests.session

**Returns:** _{'status': 'SUCCESS', 'error': '', 'token': 'abcdefrig93489', 'product': 'app_key'}_

**Return Type:** json

### Usage
```python
>>> trading.logout()

{'error': '',
 'product': 'app_key',
 'status': 'SUCCESS',
 'token': 'wefewfewfefefewfef='}
```

***

## Betting

>### APIClient.betting.list_event_types(params, session)

Sends a event type request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** List of EventTypeResult objects

**Return Type:** [resources.EventTypeResult](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourceseventtyperesult)   

### Usage
```python
>>> trading.betting.list_event_types({'filter': {}})

[<EventTypeResult>, <EventTypeResult>, ..]
```

--

>### APIClient.betting.list_competitions(params, session)

Sends a competitions request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** List of CompetitionResult objects

**Return Type:** [resources.CompetitionResult](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcescompetitionresult)    

### Usage
```python
>>> trading.betting.list_competitions({'filter': {}})

[<CompetitionResult>, <CompetitionResult>, ..]
```

--

>### APIClient.betting.list_time_ranges(params, session)

Sends a time range request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** List of TimeRangeResult objects

**Return Type:** [resources.TimeRangeResult](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcestimerangeresult)    

### Usage
```python
>>> trading.betting.list_time_ranges({"filter": {}, "granularity": "DAYS"})

[<TimeRangeResult>, <TimeRangeResult>, ..]
```

--

>### APIClient.betting.list_events(params, session)

Sends a event request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** List of EventResult objects

**Return Type:** [resources.EventResult](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourceseventresult)    

### Usage
```python
>>> trading.betting.list_events({"filter": {}})

[<EventResult>, <EventResult>, ..]
```

--

>### APIClient.betting.list_market_types(params, session)

Sends a market type request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** List of MarketTypeResult objects

**Return Type:** [resources.MarketTypeResult](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcesmarkettyperesult)    

### Usage
```python
>>> trading.betting.list_market_types({"filter": {}})

[<MarketTypeResult>, <MarketTypeResult>, ..]
```

--

>### APIClient.betting.list_countries(params, session)

Sends a countries request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** List of CountryResult objects

**Return Type:** [resources.CountryResult](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcescountryresult)    

### Usage
```python
>>> trading.betting.list_countries({"filter": {}})

[<CountryResult>, <CountryResult>, ..]
```

--

>### APIClient.betting.list_venues(params, session)

Sends a venue request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** List of VenueResult objects

**Return Type:** [resources.VenueResult](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcesvenueresult)      

### Usage
```python
>>> trading.betting.list_venues({"filter": {}})

[<VenueResult>, <VenueResult>, ..]
```

--

>### APIClient.betting.list_market_catalogue(params, session)

Sends a market catalogue request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** List of MarketCatalogue objects

**Return Type:** [resources.MarketCatalogue](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcesmarketcatalogue)      

### Usage
```python
>>> trading.betting.list_market_catalogue({
        "filter": {},
        "maxResults": "2",
        "marketProjection": ["COMPETITION", "MARKET_DESCRIPTION"]
    }))

[<MarketCatalogue>, <MarketCatalogue>]
```

--

>### APIClient.betting.list_market_book(params, session)

Sends a market book request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** List of MarketBook objects

**Return Type:** [resources.MarketBook](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcesmarketbook)    

### Usage
```python
>>> trading.betting.list_market_book({
        "marketIds":["1.126191597"],
        "priceProjection":{
            "priceData":["EX_BEST_OFFERS"]
        }
    }))

[<MarketBook>]
```

--

>### APIClient.betting.list_current_orders(params, session)

Sends a current orders request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** CurrentOrders object

**Return Type:** [resources.CurrentOrders](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcescurrentorders)   

### Usage
```python
>>> trading.betting.list_current_orders({"dateRange": {}})

<CurrentOrders>
```

--

>### APIClient.betting.list_cleared_orders(params, session)

Sends a cleared orders request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** ClearedOrders object

**Return Type:** [resources.ClearedOrders](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcesclearedorders)     

### Usage
```python
>>> trading.betting.list_cleared_orders({
        "betStatus": "SETTLED",
        "settledDateRange": {}
    })

<ClearedOrders>
```

--

>### APIClient.betting.list_market_profit_and_loss(params, session)

Sends a market profit and loss request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** MarketProfitLoss object

**Return Type:** [resources.MarketProfitLoss](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcesmarketprofitloss)    

### Usage
```python
>>> trading.betting.list_market_profit_and_loss({
        "marketIds":["1.125875377"]
    })

[<MarketProfitLoss>, <MarketProfitLoss>, ..]
```

--

>### APIClient.betting.place_orders(params, session)

Sends a place orders request.

**Parameters:**
* **params** : (dict) [request](http://docs.developer.betfair.com/docs/display/1smk3cen4v3lu3yomq5qye0ni/placeOrders)
* **session** : (optional) Requests.session

**Returns:** PlaceOrders object

**Return Type:** [resources.PlaceOrders](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcesplaceorders)     

--

>### APIClient.betting.cancel_orders(params, session)

Sends a cancel orders request.

**Parameters:**
* **params** : (dict) [request](http://docs.developer.betfair.com/docs/display/1smk3cen4v3lu3yomq5qye0ni/cancelOrders)
* **session** : (optional) Requests.session

**Returns:** CancelOrders object

**Return Type:** [resources.CancelOrders](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcescancelorders)      

--

>### APIClient.betting.update_orders(params, session)

Sends a update orders request.

**Parameters:**
* **params** : (dict) [request](http://docs.developer.betfair.com/docs/display/1smk3cen4v3lu3yomq5qye0ni/updateOrders)
* **session** : (optional) Requests.session

**Returns:** UpdateOrders object

**Return Type:** [resources.UpdateOrders](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcesupdateorders)      

--

>### APIClient.betting.replace_orders(params, session)

Sends a replace orders request.

**Parameters:**
* **params** : (dict) [request](http://docs.developer.betfair.com/docs/display/1smk3cen4v3lu3yomq5qye0ni/replaceOrders)
* **session** : (optional) Requests.session

**Returns:** ReplaceOrders object

**Return Type:** [resources.ReplaceOrders](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcesreplaceorders)   

## Account

>### APIClient.account.get_account_funds(params, session)

Sends a get account funds request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** AccountFunds object

**Return Type:** resources.account.AccountFunds  

--

>### APIClient.account.get_account_details(params, session)

Sends a get account details request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** AccountDetails object

**Return Type:** resources.account.AccountDetails  

--

>### APIClient.account.get_account_statement(params, session)

Sends a get account statement request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** AccountStatementResult object

**Return Type:** resources.account.AccountStatementResult

--

>### APIClient.account.list_currency_rates(params, session)

Sends a list currency rates request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** List of CurrencyRate objects

**Return Type:** [resources.account.CurrencyRate]

--

>### APIClient.account.transfer_funds(params, session)

Sends a transfer funds request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** TransferFunds object

**Return Type:** resources.account.TransferFunds

--


## Navigation

>### APIClient.navigation.list_navigation(session)

Sends a json navigation request.

**Parameters:**
* **session** : (optional) Requests.session

**Returns:** json object

**Return Type:** json

## Scores

>### APIClient.scores.list_race_details(params, session)

Sends a list race details request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** List of RaceDetails objects

**Return Type:** resources.account.RaceDetails

## InPlayService
## Streaming