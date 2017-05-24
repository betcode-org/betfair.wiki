## BaseResource

### Usage
```python
>>> base_resource = BaseResource(elapsed_time=2.345)
<BaseResource>

>>> base_resource._date_time_created
datetime.datetime(2016, 8, 20, 10, 35, 12, 548634)

>>> base_resource._data
{}

>>> base_resource.json()
'{}'

>>> base_resource.elapsed_time
2.345

# Streaming
>>> base_resource.streaming_unique_id
12345

>>> base_resource.streaming_update
{"op":"mcm","id":12345,"clk":"AKEIANcNANkP","pt":1478717720756,"mc":[{"id":"1.128149474"}]}

>>> base_resource.publish_time
datetime.datetime(2016, 8, 20, 10, 35, 12, 157836)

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
>### resources.AvailableEvent
>### resources.Score
>### resources.Incidents

## InPlayService

>### resources.EventTimeline
>### resources.Scores

## Streaming

## RaceCard

>### resources.RaceCard