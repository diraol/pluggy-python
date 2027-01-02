# CursorPageResponseExchangeOperations

Cursor-based paginated response for exchange operations

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**results** | [**List[ExchangeOperation]**](ExchangeOperation.md) | List of exchange operations for the current page | 
**next** | **str** | Ready-to-use query string for the next page: append it as-is to the endpoint path (GET /exchange-operations{next}). Null if there are no more results. | 

## Example

```python
from pluggy_sdk.models.cursor_page_response_exchange_operations import CursorPageResponseExchangeOperations

# TODO update the JSON string below
json = "{}"
# create an instance of CursorPageResponseExchangeOperations from a JSON string
cursor_page_response_exchange_operations_instance = CursorPageResponseExchangeOperations.from_json(json)
# print the JSON string representation of the object
print(CursorPageResponseExchangeOperations.to_json())

# convert the object into a dict
cursor_page_response_exchange_operations_dict = cursor_page_response_exchange_operations_instance.to_dict()
# create an instance of CursorPageResponseExchangeOperations from a dict
cursor_page_response_exchange_operations_from_dict = CursorPageResponseExchangeOperations.from_dict(cursor_page_response_exchange_operations_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


