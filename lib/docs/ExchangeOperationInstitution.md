# ExchangeOperationInstitution

A financial institution

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cnpj** | **str** | CNPJ, as reported by the institution. It can be alphanumeric. | 
**name** | **str** | Name of the institution | 

## Example

```python
from pluggy_sdk.models.exchange_operation_institution import ExchangeOperationInstitution

# TODO update the JSON string below
json = "{}"
# create an instance of ExchangeOperationInstitution from a JSON string
exchange_operation_institution_instance = ExchangeOperationInstitution.from_json(json)
# print the JSON string representation of the object
print(ExchangeOperationInstitution.to_json())

# convert the object into a dict
exchange_operation_institution_dict = exchange_operation_institution_instance.to_dict()
# create an instance of ExchangeOperationInstitution from a dict
exchange_operation_institution_from_dict = ExchangeOperationInstitution.from_dict(exchange_operation_institution_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


