# APIClient

>### betfairlightweight.APIClient(username, password, app_key, certs, locale, cert_files)


**Parameters:**
* **username** : Betfair username
* **password** : Betfair password
* **app_key** : Betfair application key
* **certs** : Directory for Betfair certificates, defaults to /certs/ if not provided
* **locale** : Used for identity and api urls, defaults to UK Identity URL and Global exchange API URL
  *  Identity: _UK, spain, italy, romania, w_con, europe_
  *  API: _Global_
* **cert_files** : Tuple or list for Betfair certificates.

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
>>> trading.betting.list_event_types(params={'filter': {}})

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
>>> trading.betting.list_competitions(params={'filter': {}})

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
>>> trading.betting.list_time_ranges(params={"filter": {}, "granularity": "DAYS"})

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
>>> trading.betting.list_events(params={"filter": {}})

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
>>> trading.betting.list_market_types(params={"filter": {}})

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
>>> trading.betting.list_countries(params={"filter": {}})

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
>>> trading.betting.list_venues(params={"filter": {}})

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
>>> trading.betting.list_market_catalogue(params={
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
>>> trading.betting.list_market_book(params={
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
>>> trading.betting.list_current_orders(params={"dateRange": {}})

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
>>> trading.betting.list_cleared_orders(params={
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
>>> trading.betting.list_market_profit_and_loss(params={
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

### Usage
```python
>>> trading.betting.place_orders(params={})

<PlaceOrders>
```

--

>### APIClient.betting.cancel_orders(params, session)

Sends a cancel orders request.

**Parameters:**
* **params** : (dict) [request](http://docs.developer.betfair.com/docs/display/1smk3cen4v3lu3yomq5qye0ni/cancelOrders)
* **session** : (optional) Requests.session

**Returns:** CancelOrders object

**Return Type:** [resources.CancelOrders](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcescancelorders)      

### Usage
```python
>>> trading.betting.cancel_orders(params={})

<CancelOrders>
```

--

>### APIClient.betting.update_orders(params, session)

Sends a update orders request.

**Parameters:**
* **params** : (dict) [request](http://docs.developer.betfair.com/docs/display/1smk3cen4v3lu3yomq5qye0ni/updateOrders)
* **session** : (optional) Requests.session

**Returns:** UpdateOrders object

**Return Type:** [resources.UpdateOrders](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcesupdateorders)      

### Usage
```python
>>> trading.betting.update_orders(params={})

<UpdateOrders>
```

--

>### APIClient.betting.replace_orders(params, session)

Sends a replace orders request.

**Parameters:**
* **params** : (dict) [request](http://docs.developer.betfair.com/docs/display/1smk3cen4v3lu3yomq5qye0ni/replaceOrders)
* **session** : (optional) Requests.session

**Returns:** ReplaceOrders object

**Return Type:** [resources.ReplaceOrders](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcesreplaceorders)   

### Usage
```python
>>> trading.betting.replace_orders(params={})

<ReplaceOrders>
```

## Account

>### APIClient.account.get_account_funds(params, session)

Sends a get account funds request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** AccountFunds object

**Return Type:** resources.account.AccountFunds  

### Usage
```python
>>> trading.account.get_account_funds(params={})

<AccountFunds>
```

--

>### APIClient.account.get_account_details(params, session)

Sends a get account details request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** AccountDetails object

**Return Type:** resources.account.AccountDetails  

### Usage
```python
>>> trading.account.get_account_details(params={})

<AccountDetails>
```

--

>### APIClient.account.get_account_statement(params, session)

Sends a get account statement request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** AccountStatementResult object

**Return Type:** resources.account.AccountStatementResult

### Usage
```python
>>> trading.account.get_account_statement(params={})

<AccountStatementResult>
```

--

>### APIClient.account.list_currency_rates(params, session)

Sends a list currency rates request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** List of CurrencyRate objects

**Return Type:** [resources.account.CurrencyRate]

### Usage
```python
>>> trading.account.list_currency_rates(params={})

[<CurrencyRate>, <CurrencyRate>, ..]
```

--

>### APIClient.account.transfer_funds(params, session)

Sends a transfer funds request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** TransferFunds object

**Return Type:** resources.account.TransferFunds

### Usage
```python
>>> trading.account.transfer_funds(params={
        'from': 'UK',
        'to': 'AUSTRALIAN',
        'amount': '0.01'
    })

<TransferFunds>
```

--


## Navigation

>### APIClient.navigation.list_navigation(session)

Sends a json navigation request.

**Parameters:**
* **session** : (optional) Requests.session

**Returns:** json object

**Return Type:** json

### Usage
```python
>>> trading.navigation.list_navigation()

{'event': ...}
```

## Scores

>### APIClient.scores.list_race_details(params, session)

Sends a list race details request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** List of RaceDetails objects

**Return Type:** resources.account.RaceDetails

### Usage
```python
>>> trading.scores.list_race_details(params={'marketIds': []})

[<RaceDetails>, <RaceDetails> ..]
```

## InPlayService
>### APIClient.in_play_service.get_event_timeline(event_id, session)

Sends a get event timeline request.

**Parameters:**
* **event_id** : (int) filter
* **session** : (optional) Requests.session

**Returns:** ? object

**Return Type:** resources.?

### Usage
```python
>>> trading.in_play_service.get_event_timeline(event_id=123456)

<?>
```

>### APIClient.in_play_service.get_scores(event_ids, session)

Sends a get scores request.

**Parameters:**
* **event_id** : (list) filter
* **session** : (optional) Requests.session

**Returns:** ? object

**Return Type:** resources.?

### Usage
```python
>>> trading.in_play_service.get_scores(event_ids=[123456])

[<?>, <?>, ..]
```

## Streaming

## RaceCard
>### APIClient.race_card.login(session)

Sends a login request and updates app_key.

**Parameters:**
* **session** : (optional) Requests.session

**Returns:** None

### Usage
```python
>>> trading.race_card.login()

```

>### APIClient.race_card.get_race_card(market_ids, data_entries, session)

Sends a get scores request.

**Parameters:**
* **market_ids** : (list) filter
* **data_entries** : (list) filter
* **session** : (optional) Requests.session

**Returns:** List of RaceCard objects

**Return Type:** resources.race_card.RaceCard

### Usage
```python
>>> trading.race_card.get_race_card(market_ids=['1.23456', '1.23457'],
                                    data_entries=['RACE'])

[<RaceCard>, <RaceCard>, ..]
```