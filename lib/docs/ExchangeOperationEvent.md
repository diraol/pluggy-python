# ExchangeOperationEvent

Something that happened to an exchange operation. It carries only the values the institution reported for it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sequence_number** | **str** | Sequence number of the event, assigned by the Central Bank of Brazil | 
**type** | **str** | Kind of event.  - &#x60;CONTRACTING&#x60;: The operation was contracted - &#x60;AMENDMENT&#x60;: The terms of the operation were changed - &#x60;CANCELLATION&#x60;: The operation was cancelled - &#x60;SETTLEMENT&#x60;: The operation was settled, in full or in part - &#x60;WRITE_OFF&#x60;: The operation was written off - &#x60;WRITE_OFF_REVERSAL&#x60;: A write-off was reversed - &#x60;ANNULMENT&#x60;: The operation was annulled - &#x60;OTHER&#x60;: A value not covered by the ones above | 
**var_date** | **datetime** | When the event happened | 
**due_date** | **date** | Due date of the operation | 
**exchange_rate** | [**ExchangeOperationMoney**](ExchangeOperationMoney.md) | Exchange rate, in BRL per unit of foreign currency | 
**local_amount** | [**ExchangeOperationMoney**](ExchangeOperationMoney.md) | Value of the operation in BRL | 
**foreign_amount** | [**ExchangeOperationMoney**](ExchangeOperationMoney.md) | Value of the operation in the foreign currency | 
**outstanding_balance** | [**ExchangeOperationMoney**](ExchangeOperationMoney.md) | Outstanding balance of the operation | 
**total_effective_rate** | [**ExchangeOperationMoney**](ExchangeOperationMoney.md) | Total effective rate (VET): cost in BRL per unit of foreign currency, including fees and taxes. It is not a total amount. | 
**advance_rate** | **float** | Share of the local currency advanced, as a fraction: 1 is 100% | 
**foreign_currency_delivery** | [**ExchangeOperationForeignCurrencyDelivery**](ExchangeOperationForeignCurrencyDelivery.md) | How the foreign currency is delivered | 
**category_code** | **str** | 5 digit code of the nature of the operation, as reported by the institution | 
**foreign_party** | [**ExchangeOperationEventForeignParty**](ExchangeOperationEventForeignParty.md) |  | 

## Example

```python
from pluggy_sdk.models.exchange_operation_event import ExchangeOperationEvent

# TODO update the JSON string below
json = "{}"
# create an instance of ExchangeOperationEvent from a JSON string
exchange_operation_event_instance = ExchangeOperationEvent.from_json(json)
# print the JSON string representation of the object
print(ExchangeOperationEvent.to_json())

# convert the object into a dict
exchange_operation_event_dict = exchange_operation_event_instance.to_dict()
# create an instance of ExchangeOperationEvent from a dict
exchange_operation_event_from_dict = ExchangeOperationEvent.from_dict(exchange_operation_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


