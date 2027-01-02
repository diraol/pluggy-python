# ExchangeOperationEventForeignParty

Party abroad in the event

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Name of the party | 
**country_code** | **str** | Country of the party | 
**relationship_code** | **str** | Code of the relationship between the client and the party | 

## Example

```python
from pluggy_sdk.models.exchange_operation_event_foreign_party import ExchangeOperationEventForeignParty

# TODO update the JSON string below
json = "{}"
# create an instance of ExchangeOperationEventForeignParty from a JSON string
exchange_operation_event_foreign_party_instance = ExchangeOperationEventForeignParty.from_json(json)
# print the JSON string representation of the object
print(ExchangeOperationEventForeignParty.to_json())

# convert the object into a dict
exchange_operation_event_foreign_party_dict = exchange_operation_event_foreign_party_instance.to_dict()
# create an instance of ExchangeOperationEventForeignParty from a dict
exchange_operation_event_foreign_party_from_dict = ExchangeOperationEventForeignParty.from_dict(exchange_operation_event_foreign_party_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


