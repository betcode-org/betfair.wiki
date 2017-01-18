## BaseResource

Based on a [becket](https://github.com/phalt/beckett) resource.

### Usage
```python
>>> base_resource = BaseResource(date_time_sent=datetime.datetime.now())
<BaseResource>

>>> base_resource._date_time_sent
datetime.datetime(2016, 8, 20, 10, 35, 12, 548634)

>>> base_resource._data
{}

>>> base_resource.json()
'{}'

>>> base_resource.elapsed_time
2.345

# Streaming
>>> base_resource.streaming_id
12345

>>> base_resource.publish_time
1478717720756

```

## Betting

>### resources.EventTypeResult
>### resources.CompetitionResult
>### resources.TimeRangeResult
>### resources.EventResult
>### resources.MarketTypeResult
>### resources.CountryResult
>### resources.VenueResult
>### resources.MarketCatalogue
>### resources.MarketBook
>### resources.CurrentOrders
>### resources.MarketProfitLoss
>### resources.PlaceOrders
>### resources.CancelOrders
>### resources.UpdateOrders
>### resources.ReplaceOrders

## Account

>### resources.AccountFunds
>### resources.AccountDetails
>### resources.AccountStatementResult
>### resources.CurrencyRate
>### resources.TransferFunds

## Navigation

## Scores

>### resources.RaceDetails

## InPlayService
## Streaming

## RaceCard

>### resources.RaceCard