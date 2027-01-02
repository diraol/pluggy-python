# ExchangeOperationMoney

An amount and its currency

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**amount** | **float** | Amount | 
**currency_code** | **str** | ISO 4217 currency code | 

## Example

```python
from pluggy_sdk.models.exchange_operation_money import ExchangeOperationMoney

# TODO update the JSON string below
json = "{}"
# create an instance of ExchangeOperationMoney from a JSON string
exchange_operation_money_instance = ExchangeOperationMoney.from_json(json)
# print the JSON string representation of the object
print(ExchangeOperationMoney.to_json())

# convert the object into a dict
exchange_operation_money_dict = exchange_operation_money_instance.to_dict()
# create an instance of ExchangeOperationMoney from a dict
exchange_operation_money_from_dict = ExchangeOperationMoney.from_dict(exchange_operation_money_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


