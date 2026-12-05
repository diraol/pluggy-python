# CursorPageResponseInvestmentTransactions

Cursor-based paginated response for investment transactions

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**results** | [**List[InvestmentTransaction]**](InvestmentTransaction.md) | List of investment transactions for the current page | 
**next** | **str** | Ready-to-use query string for the next page: append it as-is to the endpoint path (GET /v2/investments/{id}/transactions{next}). Null if there are no more results. | 

## Example

```python
from pluggy_sdk.models.cursor_page_response_investment_transactions import CursorPageResponseInvestmentTransactions

# TODO update the JSON string below
json = "{}"
# create an instance of CursorPageResponseInvestmentTransactions from a JSON string
cursor_page_response_investment_transactions_instance = CursorPageResponseInvestmentTransactions.from_json(json)
# print the JSON string representation of the object
print(CursorPageResponseInvestmentTransactions.to_json())

# convert the object into a dict
cursor_page_response_investment_transactions_dict = cursor_page_response_investment_transactions_instance.to_dict()
# create an instance of CursorPageResponseInvestmentTransactions from a dict
cursor_page_response_investment_transactions_from_dict = CursorPageResponseInvestmentTransactions.from_dict(cursor_page_response_investment_transactions_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


