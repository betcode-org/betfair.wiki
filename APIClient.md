# APIClient

>### betfairlightweight.APIClient(username, password, app_key, certs, locale, cert_files, lightweight)


**Parameters:**
* **username** : Betfair username
* **password** : Betfair password
* **app_key** : Betfair application key
* **certs** : Directory for Betfair certificates, defaults to /certs/ if not provided
* **locale** : Used for identity and api urls, defaults to UK Identity URL and Global exchange API URL
  *  Identity: _UK, spain, italy, romania, w_con, europe_
  *  API: _Global_
* **cert_files** : Tuple or list for Betfair certificates.
* **lightweight** : (bool) if True will return raw json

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

**Returns:** _LoginResource_

**Return Type:** json

### Usage
```python
>>> trading.login()

LoginResource
```

--

>### APIClient.keep_alive(session)

Sends a keep alive request, login time and session token updated if successful.

**Parameters:**
* **session** : (optional) Requests.session

**Returns:** _KeepAliveResource_

**Return Type:** json   

### Usage
```python
>>> trading.keep_alive()

KeepAliveResource
```

--

>### APIClient.logout(session)

Sends a logout request, login time and session token set to None.

**Parameters:**
* **session** : (optional) Requests.session

**Returns:** _LogoutResource_

**Return Type:** json

### Usage
```python
>>> trading.logout()

LogoutResource
```

***

## Betting

>### APIClient.betting.list_event_types(filter=market_filter(), locale=None, session=None, lightweight=None)

Sends a event type request.

**Parameters:**
* **filter** : (dict) market filter
* **locale** : (str) locale
* **session** : (Requests.session) reduces latency
* **lightweight** : (bool) if True will return raw json

**Returns:** List of EventTypeResult objects

**Return Type:** [resources.EventTypeResult](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourceseventtyperesult)   

### Usage
```python
>>> trading.betting.list_event_types()

[<EventTypeResult>, <EventTypeResult>, ..]
```

--

>### APIClient.betting.list_competitions(filter=market_filter(), locale=None, session=None, lightweight=None)

Sends a competitions request.

**Parameters:**
* **filter** : (dict) market filter
* **locale** : (str) locale
* **session** : (Requests.session) reduces latency
* **lightweight** : (bool) if True will return raw json

**Returns:** List of CompetitionResult objects

**Return Type:** [resources.CompetitionResult](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcescompetitionresult)    

### Usage
```python
>>> trading.betting.list_competitions()

[<CompetitionResult>, <CompetitionResult>, ..]
```

--

>### APIClient.betting.list_time_ranges(filter=market_filter(), granularity='DAYS', session=None, lightweight=None)

Sends a time range request.

**Parameters:**
* **filter** : (dict) market filter
* **granularity** : (str) time period
* **locale** : (str) locale
* **session** : (Requests.session) reduces latency
* **lightweight** : (bool) if True will return raw json

**Returns:** List of TimeRangeResult objects

**Return Type:** [resources.TimeRangeResult](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcestimerangeresult)    

### Usage
```python
>>> trading.betting.list_time_ranges()

[<TimeRangeResult>, <TimeRangeResult>, ..]
```

--

>### APIClient.betting.list_events(filter=market_filter(), locale=None, session=None, lightweight=None)

Sends a event request.

**Parameters:**
* **filter** : (dict) market filter
* **locale** : (str) locale
* **session** : (Requests.session) reduces latency
* **lightweight** : (bool) if True will return raw json

**Returns:** List of EventResult objects

**Return Type:** [resources.EventResult](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourceseventresult)    

### Usage
```python
>>> trading.betting.list_events()

[<EventResult>, <EventResult>, ..]
```

--

>### APIClient.betting.list_market_types(filter=market_filter(), locale=None, session=None, lightweight=None)

Sends a market type request.

**Parameters:**
* **filter** : (dict) market filter
* **locale** : (str) locale
* **session** : (Requests.session) reduces latency
* **lightweight** : (bool) if True will return raw json

**Returns:** List of MarketTypeResult objects

**Return Type:** [resources.MarketTypeResult](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcesmarkettyperesult)    

### Usage
```python
>>> trading.betting.list_market_types()

[<MarketTypeResult>, <MarketTypeResult>, ..]
```

--

>### APIClient.betting.list_countries(filter=market_filter(), locale=None, session=None, lightweight=None)

Sends a countries request.

**Parameters:**
* **filter** : (dict) market filter
* **locale** : (str) locale
* **session** : (Requests.session) reduces latency
* **lightweight** : (bool) if True will return raw json

**Returns:** List of CountryResult objects

**Return Type:** [resources.CountryResult](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcescountryresult)    

### Usage
```python
>>> trading.betting.list_countries()

[<CountryResult>, <CountryResult>, ..]
```

--

>### APIClient.betting.list_venues(filter=market_filter(), locale=None, session=None, lightweight=None)

Sends a venue request.

**Parameters:**
* **filter** : (dict) market filter
* **locale** : (str) locale
* **session** : (Requests.session) reduces latency
* **lightweight** : (bool) if True will return raw json

**Returns:** List of VenueResult objects

**Return Type:** [resources.VenueResult](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcesvenueresult)      

### Usage
```python
>>> trading.betting.list_venues()

[<VenueResult>, <VenueResult>, ..]
```

--

>### APIClient.betting.list_market_catalogue(filter=market_filter(), market_projection=None, sort=None, max_results=1, locale=None, session=None, lightweight=None)

Sends a market catalogue request.

**Parameters:**
* **filter** : (dict) market filter
* **locale** : (str) locale
* **session** : (Requests.session) reduces latency
* **lightweight** : (bool) if True will return raw json

**Returns:** List of MarketCatalogue objects

**Return Type:** [resources.MarketCatalogue](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcesmarketcatalogue)      

### Usage
```python
>>> trading.betting.list_market_catalogue()

[<MarketCatalogue>, <MarketCatalogue>]
```

--

>### APIClient.betting.list_market_book(market_ids, price_projection=None, order_projection=None, match_projection=None, include_overall_position=None, partition_matched_by_strategy_ref=None, customer_strategy_refs=None, currency_code=None, matched_since=None, bet_ids=None, locale=None, session=None, lightweight=None)

Sends a market book request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** List of MarketBook objects

**Return Type:** [resources.MarketBook](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcesmarketbook)    

### Usage
```python
>>> trading.betting.list_market_book(market_ids=[])

[<MarketBook>]
```

--

>### APIClient.betting.list_current_orders(bet_ids=None, market_ids=None, order_projection=None, customer_order_refs=None, customer_strategy_refs=None, date_range=time_range(), order_by=None, sort_dir=None, from_record=None, record_count=None, session=None, lightweight=None)

Sends a current orders request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** CurrentOrders object

**Return Type:** [resources.CurrentOrders](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcescurrentorders)   

### Usage
```python
>>> trading.betting.list_current_orders()

<CurrentOrders>
```

--

>### APIClient.betting.list_cleared_orders(bet_status='SETTLED', event_type_ids=None, event_ids=None, market_ids=None, runner_ids=None, bet_ids=None, customer_order_refs=None, customer_strategy_refs=None, side=None, settled_date_range=time_range(), group_by=None, include_item_description=None, locale=None, from_record=None, record_count=None, session=None, lightweight=None)

Sends a cleared orders request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** ClearedOrders object

**Return Type:** [resources.ClearedOrders](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcesclearedorders)     

### Usage
```python
>>> trading.betting.list_cleared_orders()

<ClearedOrders>
```

--

>### APIClient.betting.list_market_profit_and_loss(market_ids, include_settled_bets=None, include_bsp_bets=None, net_of_commission=None, session=None, lightweight=None)

Sends a market profit and loss request.

**Parameters:**
* **params** : (dict) filter
* **session** : (optional) Requests.session

**Returns:** MarketProfitLoss object

**Return Type:** [resources.MarketProfitLoss](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcesmarketprofitloss)    

### Usage
```python
>>> trading.betting.list_market_profit_and_loss(market_ids=[])

[<MarketProfitLoss>, <MarketProfitLoss>, ..]
```

--

>### APIClient.betting.place_orders(market_id, instructions, customer_ref=None, market_version=None, customer_strategy_ref=None, async=None, session=None, lightweight=None)

Sends a place orders request.

**Parameters:**
* **params** : (dict) [request](http://docs.developer.betfair.com/docs/display/1smk3cen4v3lu3yomq5qye0ni/placeOrders)
* **session** : (optional) Requests.session

**Returns:** PlaceOrders object

**Return Type:** [resources.PlaceOrders](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcesplaceorders)     

### Usage
```python
>>> trading.betting.place_orders(market_id='', instructions={})

<PlaceOrders>
```

--

>### APIClient.betting.cancel_orders(market_id=None, instructions=None, customer_ref=None, session=None, lightweight=None)

Sends a cancel orders request.

**Parameters:**
* **params** : (dict) [request](http://docs.developer.betfair.com/docs/display/1smk3cen4v3lu3yomq5qye0ni/cancelOrders)
* **session** : (optional) Requests.session

**Returns:** CancelOrders object

**Return Type:** [resources.CancelOrders](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcescancelorders)      

### Usage
```python
>>> trading.betting.cancel_orders()

<CancelOrders>
```

--

>### APIClient.betting.update_orders(market_id, instructions, customer_ref=None, session=None, lightweight=None)

Sends a update orders request.

**Parameters:**
* **params** : (dict) [request](http://docs.developer.betfair.com/docs/display/1smk3cen4v3lu3yomq5qye0ni/updateOrders)
* **session** : (optional) Requests.session

**Returns:** UpdateOrders object

**Return Type:** [resources.UpdateOrders](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcesupdateorders)      

### Usage
```python
>>> trading.betting.update_orders(market_id='', instructions={})

<UpdateOrders>
```

--

>### APIClient.betting.replace_orders(market_id, instructions, customer_ref=None, market_version=None, async=None, session=None, lightweight=None)

Sends a replace orders request.

**Parameters:**
* **params** : (dict) [request](http://docs.developer.betfair.com/docs/display/1smk3cen4v3lu3yomq5qye0ni/replaceOrders)
* **session** : (optional) Requests.session

**Returns:** ReplaceOrders object

**Return Type:** [resources.ReplaceOrders](https://github.com/LiamPa/betfairlightweight/wiki/Resources#resourcesreplaceorders)   

### Usage
```python
>>> trading.betting.replace_orders(market_id='', instructions={})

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