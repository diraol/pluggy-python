# pluggy_sdk.ItemsApi

All URIs are relative to *https://api.pluggy.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**items_create**](ItemsApi.md#items_create) | **POST** /items | Create
[**items_delete**](ItemsApi.md#items_delete) | **DELETE** /items/{id} | Delete
[**items_disable_autosync**](ItemsApi.md#items_disable_autosync) | **PATCH** /items/{id}/disable-auto-sync | Disable item auto sync
[**items_list_by_cursor**](ItemsApi.md#items_list_by_cursor) | **GET** /v2/items | List
[**items_resources**](ItemsApi.md#items_resources) | **GET** /items/{id}/resources | List Item resources
[**items_retrieve**](ItemsApi.md#items_retrieve) | **GET** /items/{id} | Retrieve
[**items_send_mfa**](ItemsApi.md#items_send_mfa) | **POST** /items/{id}/mfa | Send MFA
[**items_update**](ItemsApi.md#items_update) | **PATCH** /items/{id} | Update


# **items_create**
> Item items_create(create_item, pluggy_consent_version=pluggy_consent_version)

Create

Creates a item and syncs all the products with the financial institution, using as credentials the sent parameters.

### Example

* Api Key Authentication (default):

```python
import pluggy_sdk
from pluggy_sdk.models.create_item import CreateItem
from pluggy_sdk.models.item import Item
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
    api_instance = pluggy_sdk.ItemsApi(api_client)
    create_item = {"connectorId":2,"parameters":{"user":"user-ok","password":"password-ok"},"webhookUrl":"https://example.com/webhook"} # CreateItem | 
    pluggy_consent_version = 'pluggy_consent_version_example' # str | Exact document version explicitly accepted in the Connect widget. Must have been issued for this authenticated connect-token session. Required when the connect token's `options.products` includes `SCR` (400 `CONSENT_TERMS_VERSION_REQUIRED` without it). Otherwise optional for legacy integrations; omission does not record a T&C acceptance. (optional)

    try:
        # Create
        api_response = api_instance.items_create(create_item, pluggy_consent_version=pluggy_consent_version)
        print("The response of ItemsApi->items_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ItemsApi->items_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_item** | [**CreateItem**](CreateItem.md)|  | 
 **pluggy_consent_version** | **str**| Exact document version explicitly accepted in the Connect widget. Must have been issued for this authenticated connect-token session. Required when the connect token&#39;s &#x60;options.products&#x60; includes &#x60;SCR&#x60; (400 &#x60;CONSENT_TERMS_VERSION_REQUIRED&#x60; without it). Otherwise optional for legacy integrations; omission does not record a T&amp;C acceptance. | [optional] 

### Return type

[**Item**](Item.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Created item |  -  |
**400** | Invalid parameters |  -  |
**409** | There is a conflict creating an item |  -  |
**500** | Unexpected error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **items_delete**
> ICountResponse items_delete(id)

Delete

Delete the item by its primary identifier

### Example

* Api Key Authentication (default):

```python
import pluggy_sdk
from pluggy_sdk.models.i_count_response import ICountResponse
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
    api_instance = pluggy_sdk.ItemsApi(api_client)
    id = UUID('d0f8a8c0-e8e3-11e9-b210-d663bd873d93') # UUID | Item primary identifier

    try:
        # Delete
        api_response = api_instance.items_delete(id)
        print("The response of ItemsApi->items_delete:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ItemsApi->items_delete: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **UUID**| Item primary identifier | 

### Return type

[**ICountResponse**](ICountResponse.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Item was deleted |  -  |
**404** | Item not found |  -  |
**500** | Server Internal Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **items_disable_autosync**
> Item items_disable_autosync(id)

Disable item auto sync

When client disables auto sync, the item will not be updated automatically anymore, until the client force an item update.

### Example

* Api Key Authentication (default):

```python
import pluggy_sdk
from pluggy_sdk.models.item import Item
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
    api_instance = pluggy_sdk.ItemsApi(api_client)
    id = UUID('d0e8448e-0156-4b4a-ae6c-3e2a6d9bff5c') # UUID | Item primary identifier

    try:
        # Disable item auto sync
        api_response = api_instance.items_disable_autosync(id)
        print("The response of ItemsApi->items_disable_autosync:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ItemsApi->items_disable_autosync: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **UUID**| Item primary identifier | 

### Return type

[**Item**](Item.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Item auto sync was disabled |  -  |
**404** | Item not found |  -  |
**500** | Server Internal Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **items_list_by_cursor**
> CursorPageResponseItems items_list_by_cursor(client_user_id=client_user_id, connector_id=connector_id, after=after)

List

Recovers your items using cursor-based pagination, most recently created first.

This endpoint is opt-in: it is disabled by default and must be enabled for your team. Contact support if you want access.

### Example

* Api Key Authentication (default):

```python
import pluggy_sdk
from pluggy_sdk.models.cursor_page_response_items import CursorPageResponseItems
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
    api_instance = pluggy_sdk.ItemsApi(api_client)
    client_user_id = 'user-1234' # str | Filter by the identifier you assigned to the end user (optional)
    connector_id = 201 # int | Filter by the institution (connector) identifier (optional)
    after = 'after_example' # str | Cursor for the next page. Use the 'next' value of the previous response; do not build it yourself. (optional)

    try:
        # List
        api_response = api_instance.items_list_by_cursor(client_user_id=client_user_id, connector_id=connector_id, after=after)
        print("The response of ItemsApi->items_list_by_cursor:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ItemsApi->items_list_by_cursor: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **client_user_id** | **str**| Filter by the identifier you assigned to the end user | [optional] 
 **connector_id** | **int**| Filter by the institution (connector) identifier | [optional] 
 **after** | **str**| Cursor for the next page. Use the &#39;next&#39; value of the previous response; do not build it yourself. | [optional] 

### Return type

[**CursorPageResponseItems**](CursorPageResponseItems.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Retrieve a list of your items using cursor-based pagination |  -  |
**400** | Missing or invalid parameter |  -  |
**403** | The feature is not enabled for this client |  -  |
**500** | Server Internal Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **items_resources**
> ItemsResources200Response items_resources(id, page_size=page_size, page=page, status=status)

List Item resources

Open Finance only. Lists the resources the financial institution declared for this item's consent, exactly as the institution reported them.

Use it to answer what a consent actually covers, and what the institution says about each part of it. A resource reported as `PENDING_AUTHORISATION` or `UNAVAILABLE` explains an absent product, and is something the end user can act on at their bank.

Whether Pluggy holds the matching record is a separate question: use the product endpoints (`/accounts`, `/investments`, `/loans`) and the Item's `statusDetail` for that.

The list is a snapshot from the last execution that reached the institution, so it can be older than the item itself. The Item's `resourcesCollectedAt` says when it was taken — and an empty list means the institution shared nothing only when that field is set; when it is `null`, the list was never obtained.

Items on non Open Finance connectors return an empty page rather than an error.

### Example

* Api Key Authentication (default):

```python
import pluggy_sdk
from pluggy_sdk.models.items_resources200_response import ItemsResources200Response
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
    api_instance = pluggy_sdk.ItemsApi(api_client)
    id = UUID('d0e8448e-0156-4b4a-ae6c-3e2a6d9bff5c') # UUID | Item primary identifier
    page_size = 50 # float | Page size for the paging request, default: 500 (optional)
    page = 1 # float | Page number for the paging request, default: 1 (optional)
    status = 'PENDING_AUTHORISATION' # str | Only resources with this status, spelled as Open Finance reports it. `PENDING_AUTHORISATION` lists what is still awaiting authorization at the institution. (optional)

    try:
        # List Item resources
        api_response = api_instance.items_resources(id, page_size=page_size, page=page, status=status)
        print("The response of ItemsApi->items_resources:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ItemsApi->items_resources: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **UUID**| Item primary identifier | 
 **page_size** | **float**| Page size for the paging request, default: 500 | [optional] 
 **page** | **float**| Page number for the paging request, default: 1 | [optional] 
 **status** | **str**| Only resources with this status, spelled as Open Finance reports it. &#x60;PENDING_AUTHORISATION&#x60; lists what is still awaiting authorization at the institution. | [optional] 

### Return type

[**ItemsResources200Response**](ItemsResources200Response.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The resources declared for the item&#39;s consent |  -  |
**404** | Item not found |  -  |
**500** | Server Internal Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **items_retrieve**
> Item items_retrieve(id)

Retrieve

Recovers the item resource by its id

### Example

* Api Key Authentication (default):

```python
import pluggy_sdk
from pluggy_sdk.models.item import Item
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
    api_instance = pluggy_sdk.ItemsApi(api_client)
    id = UUID('d0f8a8c0-e8e3-11e9-b210-d663bd873d93') # UUID | Item primary identifier

    try:
        # Retrieve
        api_response = api_instance.items_retrieve(id)
        print("The response of ItemsApi->items_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ItemsApi->items_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **UUID**| Item primary identifier | 

### Return type

[**Item**](Item.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Item was retrieved |  -  |
**404** | Item not found |  -  |
**500** | Server Internal Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **items_send_mfa**
> Item items_send_mfa(id, request_body)

Send MFA

When item is Waiting User Input, this method allows to submit multi-factor authentication value

### Example

* Api Key Authentication (default):

```python
import pluggy_sdk
from pluggy_sdk.models.item import Item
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
    api_instance = pluggy_sdk.ItemsApi(api_client)
    id = UUID('d0e8448e-0156-4b4a-ae6c-3e2a6d9bff5c') # UUID | Item primary identifier
    request_body = {'key': 'request_body_example'} # Dict[str, str] | 

    try:
        # Send MFA
        api_response = api_instance.items_send_mfa(id, request_body)
        print("The response of ItemsApi->items_send_mfa:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ItemsApi->items_send_mfa: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **UUID**| Item primary identifier | 
 **request_body** | [**Dict[str, str]**](str.md)|  | 

### Return type

[**Item**](Item.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Parameter was sent correctly |  -  |
**404** | Item not found |  -  |
**500** | Server Internal Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **items_update**
> Item items_update(id, update_item=update_item)

Update

Triggers new syncronization for the Item, optionally updating the stored credentials.

### Example

* Api Key Authentication (default):

```python
import pluggy_sdk
from pluggy_sdk.models.item import Item
from pluggy_sdk.models.update_item import UpdateItem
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
    api_instance = pluggy_sdk.ItemsApi(api_client)
    id = UUID('d0f8a8c0-e8e3-11e9-b210-d663bd873d93') # UUID | Item primary identifier
    update_item = {"webhookUrl":"https://example.com/webhook","clientUserId":"My User App Id","parameters":{"user":"user-ok","password":"password-ok"}} # UpdateItem | Update item request (optional)

    try:
        # Update
        api_response = api_instance.items_update(id, update_item=update_item)
        print("The response of ItemsApi->items_update:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ItemsApi->items_update: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **UUID**| Item primary identifier | 
 **update_item** | [**UpdateItem**](UpdateItem.md)| Update item request | [optional] 

### Return type

[**Item**](Item.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Update the item was successful, new sync was triggered |  -  |
**400** | Invalid parameters |  -  |
**404** | Item not found, or its connector was removed from Pluggy and the item can no longer be updated |  -  |
**409** | There is a conflict updating the item |  -  |
**500** | Server Internal Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

