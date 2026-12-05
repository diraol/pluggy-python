# CursorPageResponseInvestments

Cursor-based paginated response for investments

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**results** | [**List[Investment]**](Investment.md) | List of investments for the current page. This endpoint never populates &#x60;transactions&#x60;: read an investment&#39;s transactions from &#x60;GET /v2/investments/{id}/transactions&#x60;. | 
**next** | **str** | Ready-to-use query string for the next page: append it as-is to the endpoint path (GET /v2/investments{next}). Null if there are no more results. | 

## Example

```python
from pluggy_sdk.models.cursor_page_response_investments import CursorPageResponseInvestments

# TODO update the JSON string below
json = "{}"
# create an instance of CursorPageResponseInvestments from a JSON string
cursor_page_response_investments_instance = CursorPageResponseInvestments.from_json(json)
# print the JSON string representation of the object
print(CursorPageResponseInvestments.to_json())

# convert the object into a dict
cursor_page_response_investments_dict = cursor_page_response_investments_instance.to_dict()
# create an instance of CursorPageResponseInvestments from a dict
cursor_page_response_investments_from_dict = CursorPageResponseInvestments.from_dict(cursor_page_response_investments_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


