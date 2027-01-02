# pluggy_sdk.ExchangeOperationApi

All URIs are relative to *https://api.pluggy.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**exchange_operations_list_by_cursor**](ExchangeOperationApi.md#exchange_operations_list_by_cursor) | **GET** /exchange-operations | List exchange operations by cursor
[**exchange_operations_retrieve**](ExchangeOperationApi.md#exchange_operations_retrieve) | **GET** /exchange-operations/{id} | Retrieve


# **exchange_operations_list_by_cursor**
> CursorPageResponseExchangeOperations exchange_operations_list_by_cursor(item_id, after=after)

List exchange operations by cursor

Recovers the foreign exchange operations of an item, the most recently collected first, using cursor-based pagination. The page is empty when the item does not exist or its data cannot be read. Operations of items shared through MeuPluggy are not available. An operation keeps the values it was contracted with: amendments appear only in `events`, except for the outstanding balance and the due date.

### Example

* Api Key Authentication (default):

```python
import pluggy_sdk
from pluggy_sdk.models.cursor_page_response_exchange_operations import CursorPageResponseExchangeOperations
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
    api_instance = pluggy_sdk.ExchangeOperationApi(api_client)
    item_id = UUID('a5c763cb-0952-457b-9936-630f79c5b016') # UUID | Item primary identifier
    after = 'after_example' # str | Opaque cursor taken from the `after` query parameter of the previous page's `next` value. Omit it to read the first page. Never build or decode it yourself. (optional)

    try:
        # List exchange operations by cursor
        api_response = api_instance.exchange_operations_list_by_cursor(item_id, after=after)
        print("The response of ExchangeOperationApi->exchange_operations_list_by_cursor:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ExchangeOperationApi->exchange_operations_list_by_cursor: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **item_id** | **UUID**| Item primary identifier | 
 **after** | **str**| Opaque cursor taken from the &#x60;after&#x60; query parameter of the previous page&#39;s &#x60;next&#x60; value. Omit it to read the first page. Never build or decode it yourself. | [optional] 

### Return type

[**CursorPageResponseExchangeOperations**](CursorPageResponseExchangeOperations.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Retrieve a list of exchange operations for an item using cursor-based pagination |  -  |
**400** | Missing or invalid parameter |  -  |
**500** | Server Internal Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **exchange_operations_retrieve**
> ExchangeOperation exchange_operations_retrieve(id)

Retrieve

Recovers an exchange operation by its id. An operation keeps the values it was contracted with: amendments appear only in `events`, except for the outstanding balance and the due date.

### Example

* Api Key Authentication (default):

```python
import pluggy_sdk
from pluggy_sdk.models.exchange_operation import ExchangeOperation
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
    api_instance = pluggy_sdk.ExchangeOperationApi(api_client)
    id = UUID('0b0c2c5e-5a0c-4b7e-9a63-0d4e8a1c2f11') # UUID | Exchange operation primary identifier

    try:
        # Retrieve
        api_response = api_instance.exchange_operations_retrieve(id)
        print("The response of ExchangeOperationApi->exchange_operations_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ExchangeOperationApi->exchange_operations_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **UUID**| Exchange operation primary identifier | 

### Return type

[**ExchangeOperation**](ExchangeOperation.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Retrieve an exchange operation. |  -  |
**404** | Exchange operation not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

