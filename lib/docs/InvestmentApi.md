# pluggy_sdk.InvestmentApi

All URIs are relative to *https://api.pluggy.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**investment_transactions_list**](InvestmentApi.md#investment_transactions_list) | **GET** /investments/{id}/transactions | List investment transactions
[**investment_transactions_list_by_cursor**](InvestmentApi.md#investment_transactions_list_by_cursor) | **GET** /v2/investments/{id}/transactions | List investment transactions by cursor
[**investments_list**](InvestmentApi.md#investments_list) | **GET** /investments | List
[**investments_list_by_cursor**](InvestmentApi.md#investments_list_by_cursor) | **GET** /v2/investments | List investments by cursor
[**investments_retrieve**](InvestmentApi.md#investments_retrieve) | **GET** /investments/{id} | Retrieve


# **investment_transactions_list**
> PageResponseInvestmentTransactions investment_transactions_list(id, page_size=page_size, page=page, investment_id=investment_id, ids=ids, var_from=var_from, to=to, created_at_from=created_at_from)

List investment transactions

Recovers all investment transactions for the investment provided

### Example

* Api Key Authentication (default):

```python
import pluggy_sdk
from pluggy_sdk.models.page_response_investment_transactions import PageResponseInvestmentTransactions
from pluggy_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.pluggy.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = pluggy_sdk.Configuration(
    host = "https://api.pluggy.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: default
configuration.api_key['default'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['default'] = 'Bearer'

# Enter a context with an instance of the API client
with pluggy_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pluggy_sdk.InvestmentApi(api_client)
    id = UUID('562b795d-1653-429f-be86-74ead9502813') # UUID | Investment primary identifier
    page_size = 50 # float | Page size for the paging request, default: 500 (optional)
    page = 1 # float | Page number for the paging request, default: 1 (optional)
    investment_id = UUID('562b795d-1653-429f-be86-74ead9502813') # UUID | Investment primary identifier. Optional, and redundant with the path: if sent, it must be equal to the `id` in the path, otherwise the request fails with 400 (optional)
    ids = [a8534c85-53ce-4f21-94d7-50e9d2ee4957, 05c693bf-c196-47ea-a28c-8251d6bb8a06] # List[UUID] | Array of investment transaction identifiers, comma separated. If defined, 'from', 'to' and 'createdAtFrom' parameters will be discarded. Maximum of 500 ids per request. (optional)
    var_from = '2020-10-13' # datetime | Filter transactions whose date is greater than or equal to this date. Format (yyyy-mm-dd) (optional)
    to = '2020-10-15' # datetime | Filter transactions whose date is lower than or equal to this date (the whole day is included). Format (yyyy-mm-dd) (optional)
    created_at_from = '2020-10-13T03:00:00.000Z' # datetime | Filter greater than createdAt. Format (yyyy-mm-ddThh:mm:ss.000Z) (optional)

    try:
        # List investment transactions
        api_response = api_instance.investment_transactions_list(id, page_size=page_size, page=page, investment_id=investment_id, ids=ids, var_from=var_from, to=to, created_at_from=created_at_from)
        print("The response of InvestmentApi->investment_transactions_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestmentApi->investment_transactions_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **UUID**| Investment primary identifier | 
 **page_size** | **float**| Page size for the paging request, default: 500 | [optional] 
 **page** | **float**| Page number for the paging request, default: 1 | [optional] 
 **investment_id** | **UUID**| Investment primary identifier. Optional, and redundant with the path: if sent, it must be equal to the &#x60;id&#x60; in the path, otherwise the request fails with 400 | [optional] 
 **ids** | [**List[UUID]**](UUID.md)| Array of investment transaction identifiers, comma separated. If defined, &#39;from&#39;, &#39;to&#39; and &#39;createdAtFrom&#39; parameters will be discarded. Maximum of 500 ids per request. | [optional] 
 **var_from** | **datetime**| Filter transactions whose date is greater than or equal to this date. Format (yyyy-mm-dd) | [optional] 
 **to** | **datetime**| Filter transactions whose date is lower than or equal to this date (the whole day is included). Format (yyyy-mm-dd) | [optional] 
 **created_at_from** | **datetime**| Filter greater than createdAt. Format (yyyy-mm-ddThh:mm:ss.000Z) | [optional] 

### Return type

[**PageResponseInvestmentTransactions**](PageResponseInvestmentTransactions.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Retrieve a list of all transactions for an investment |  -  |
**500** | Server Internal Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **investment_transactions_list_by_cursor**
> CursorPageResponseInvestmentTransactions investment_transactions_list_by_cursor(id, ids=ids, date_from=date_from, date_to=date_to, created_at_from=created_at_from, after=after)

List investment transactions by cursor

Recovers the transactions of an investment, newest first, using cursor-based pagination. `dateFrom`, `dateTo`, `createdAtFrom` and `ids` behave as on GET /v2/transactions: `ids` narrows the date range instead of replacing it.

### Example

* Api Key Authentication (default):

```python
import pluggy_sdk
from pluggy_sdk.models.cursor_page_response_investment_transactions import CursorPageResponseInvestmentTransactions
from pluggy_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.pluggy.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = pluggy_sdk.Configuration(
    host = "https://api.pluggy.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: default
configuration.api_key['default'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['default'] = 'Bearer'

# Enter a context with an instance of the API client
with pluggy_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pluggy_sdk.InvestmentApi(api_client)
    id = UUID('562b795d-1653-429f-be86-74ead9502813') # UUID | Investment primary identifier
    ids = [a8534c85-53ce-4f21-94d7-50e9d2ee4957, 05c693bf-c196-47ea-a28c-8251d6bb8a06] # List[UUID] | Array of investment transaction identifiers, comma separated. Combines with 'dateFrom', 'dateTo' and 'createdAtFrom': the result is the listed transactions that also match those filters. Maximum of 500 ids per request. (optional)
    date_from = '2020-10-13' # datetime | Filter transactions whose date is greater than or equal to this date. Format (yyyy-mm-dd) (optional)
    date_to = '2020-10-15' # datetime | Filter transactions whose date is lower than or equal to this date (the whole day is included). Format (yyyy-mm-dd) (optional)
    created_at_from = '2020-10-13T03:00:00.000Z' # datetime | Filter greater than createdAt. Format (yyyy-mm-ddThh:mm:ss.000Z) (optional)
    after = 'MjAyMC0xMC0xNVQwMDowMDowMC4wMDBafGE4NTM0Yzg1LTUzY2UtNGYyMS05NGQ3LTUwZTlkMmVlNDk1Nw==' # str | Opaque cursor taken from the `after` query parameter of the previous page's `next` value. Omit it to read the first page. Never build or decode it yourself. (optional)

    try:
        # List investment transactions by cursor
        api_response = api_instance.investment_transactions_list_by_cursor(id, ids=ids, date_from=date_from, date_to=date_to, created_at_from=created_at_from, after=after)
        print("The response of InvestmentApi->investment_transactions_list_by_cursor:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestmentApi->investment_transactions_list_by_cursor: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **UUID**| Investment primary identifier | 
 **ids** | [**List[UUID]**](UUID.md)| Array of investment transaction identifiers, comma separated. Combines with &#39;dateFrom&#39;, &#39;dateTo&#39; and &#39;createdAtFrom&#39;: the result is the listed transactions that also match those filters. Maximum of 500 ids per request. | [optional] 
 **date_from** | **datetime**| Filter transactions whose date is greater than or equal to this date. Format (yyyy-mm-dd) | [optional] 
 **date_to** | **datetime**| Filter transactions whose date is lower than or equal to this date (the whole day is included). Format (yyyy-mm-dd) | [optional] 
 **created_at_from** | **datetime**| Filter greater than createdAt. Format (yyyy-mm-ddThh:mm:ss.000Z) | [optional] 
 **after** | **str**| Opaque cursor taken from the &#x60;after&#x60; query parameter of the previous page&#39;s &#x60;next&#x60; value. Omit it to read the first page. Never build or decode it yourself. | [optional] 

### Return type

[**CursorPageResponseInvestmentTransactions**](CursorPageResponseInvestmentTransactions.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Retrieve a list of transactions for an investment using cursor-based pagination |  -  |
**400** | Missing or invalid parameter |  -  |
**500** | Server Internal Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **investments_list**
> InvestmentsList200Response investments_list(item_id, type=type, page_size=page_size, page=page)

List

Recovers all investments collected for the item provided

### Example

* Api Key Authentication (default):

```python
import pluggy_sdk
from pluggy_sdk.models.investments_list200_response import InvestmentsList200Response
from pluggy_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.pluggy.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = pluggy_sdk.Configuration(
    host = "https://api.pluggy.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: default
configuration.api_key['default'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['default'] = 'Bearer'

# Enter a context with an instance of the API client
with pluggy_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pluggy_sdk.InvestmentApi(api_client)
    item_id = UUID('d0e8a7f0-6d86-11ea-b77f-2e728ce88125') # UUID | Item's primary identifier
    type = 'type_example' # str | Investment's type to filter (optional)
    page_size = 50 # float | Page size for the paging request, default: 500 (optional)
    page = 1 # float | Page number for the paging request, default: 1 (optional)

    try:
        # List
        api_response = api_instance.investments_list(item_id, type=type, page_size=page_size, page=page)
        print("The response of InvestmentApi->investments_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestmentApi->investments_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **item_id** | **UUID**| Item&#39;s primary identifier | 
 **type** | **str**| Investment&#39;s type to filter | [optional] 
 **page_size** | **float**| Page size for the paging request, default: 500 | [optional] 
 **page** | **float**| Page number for the paging request, default: 1 | [optional] 

### Return type

[**InvestmentsList200Response**](InvestmentsList200Response.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Retrieve a list of all investments |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **investments_list_by_cursor**
> CursorPageResponseInvestments investments_list_by_cursor(item_id, type=type, after=after)

List investments by cursor

Recovers the investments of an item, newest first, using cursor-based pagination. Unlike GET /investments, the response never embeds each investment's transactions: read them from GET /v2/investments/{id}/transactions.

### Example

* Api Key Authentication (default):

```python
import pluggy_sdk
from pluggy_sdk.models.cursor_page_response_investments import CursorPageResponseInvestments
from pluggy_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.pluggy.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = pluggy_sdk.Configuration(
    host = "https://api.pluggy.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: default
configuration.api_key['default'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['default'] = 'Bearer'

# Enter a context with an instance of the API client
with pluggy_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pluggy_sdk.InvestmentApi(api_client)
    item_id = UUID('a0d3e26c-3e9b-4b4a-a6c5-7e8e0b14a6a1') # UUID | Item primary identifier
    type = 'type_example' # str | Investment's type to filter (optional)
    after = 'MjAyMC0xMC0xNVQwMDowMDowMC4wMDBafGE4NTM0Yzg1LTUzY2UtNGYyMS05NGQ3LTUwZTlkMmVlNDk1Nw==' # str | Opaque cursor taken from the `after` query parameter of the previous page's `next` value. Omit it to read the first page. Never build or decode it yourself. (optional)

    try:
        # List investments by cursor
        api_response = api_instance.investments_list_by_cursor(item_id, type=type, after=after)
        print("The response of InvestmentApi->investments_list_by_cursor:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestmentApi->investments_list_by_cursor: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **item_id** | **UUID**| Item primary identifier | 
 **type** | **str**| Investment&#39;s type to filter | [optional] 
 **after** | **str**| Opaque cursor taken from the &#x60;after&#x60; query parameter of the previous page&#39;s &#x60;next&#x60; value. Omit it to read the first page. Never build or decode it yourself. | [optional] 

### Return type

[**CursorPageResponseInvestments**](CursorPageResponseInvestments.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Retrieve a list of investments for an item using cursor-based pagination |  -  |
**400** | Missing or invalid parameter |  -  |
**500** | Server Internal Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **investments_retrieve**
> Investment investments_retrieve(id)

Retrieve

Recovers the investment resource by its id

### Example

* Api Key Authentication (default):

```python
import pluggy_sdk
from pluggy_sdk.models.investment import Investment
from pluggy_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.pluggy.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = pluggy_sdk.Configuration(
    host = "https://api.pluggy.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: default
configuration.api_key['default'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['default'] = 'Bearer'

# Enter a context with an instance of the API client
with pluggy_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pluggy_sdk.InvestmentApi(api_client)
    id = UUID('d0e8a7f0-6d86-11ea-b77f-2e728ce88125') # UUID | investment primary identifier

    try:
        # Retrieve
        api_response = api_instance.investments_retrieve(id)
        print("The response of InvestmentApi->investments_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestmentApi->investments_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **UUID**| investment primary identifier | 

### Return type

[**Investment**](Investment.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Retrieve an investment. |  -  |
**404** | Investment not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

