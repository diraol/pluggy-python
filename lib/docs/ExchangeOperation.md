# ExchangeOperation

A foreign exchange operation. Amendments are not applied to it: apart from `outstandingBalance` and `dueDate`, it keeps the values it was contracted with, and later changes appear only in `events`.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | Primary identifier | 
**item_id** | **UUID** | Identifier of the item linked to the operation | 
**provider_id** | **str** | Identifier of the operation at the institution | 
**operation_number** | **str** | Registration number of the operation at the Central Bank of Brazil. An operation can be shared before it has one. | 
**type** | **str** | Type of operation: the value the institution reports.  - &#x60;BUY&#x60;: Reported as a purchase of foreign currency - &#x60;SELL&#x60;: Reported as a sale of foreign currency | 
**operation_date** | **datetime** | When the operation was contracted | 
**due_date** | **date** | Due date of the operation | 
**institution** | [**ExchangeOperationInstitution**](ExchangeOperationInstitution.md) | Institution authorized to carry out the operation | 
**intermediary** | [**ExchangeOperationInstitution**](ExchangeOperationInstitution.md) | Intermediary institution of the operation | 
**exchange_rate** | [**ExchangeOperationMoney**](ExchangeOperationMoney.md) | Exchange rate, in BRL per unit of foreign currency | 
**local_amount** | [**ExchangeOperationMoney**](ExchangeOperationMoney.md) | Value of the operation in BRL | 
**foreign_amount** | [**ExchangeOperationMoney**](ExchangeOperationMoney.md) | Value of the operation in the foreign currency | 
**outstanding_balance** | [**ExchangeOperationMoney**](ExchangeOperationMoney.md) | Outstanding balance of the operation | 
**total_effective_rate** | [**ExchangeOperationMoney**](ExchangeOperationMoney.md) | Total effective rate (VET): cost in BRL per unit of foreign currency, including fees and taxes. It is not a total amount. | 
**advance_rate** | **float** | Share of the local currency advanced, as a fraction: 1 is 100% | 
**foreign_currency_delivery** | [**ExchangeOperationForeignCurrencyDelivery**](ExchangeOperationForeignCurrencyDelivery.md) | How the foreign currency is delivered | 
**category_code** | **str** | 5 digit code of the nature of the operation, as reported by the institution | 
**events** | [**List[ExchangeOperationEvent]**](ExchangeOperationEvent.md) | Events of the operation, oldest first. &#x60;null&#x60; when they were never collected, empty when the institution has none. | 
**created_at** | **datetime** | When the operation was first stored | 
**updated_at** | **datetime** | When the operation was last stored | 

## Example

```python
from pluggy_sdk.models.exchange_operation import ExchangeOperation

# TODO update the JSON string below
json = "{}"
# create an instance of ExchangeOperation from a JSON string
exchange_operation_instance = ExchangeOperation.from_json(json)
# print the JSON string representation of the object
print(ExchangeOperation.to_json())

# convert the object into a dict
exchange_operation_dict = exchange_operation_instance.to_dict()
# create an instance of ExchangeOperation from a dict
exchange_operation_from_dict = ExchangeOperation.from_dict(exchange_operation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


