# pluggy_sdk.WebhookApi

All URIs are relative to *https://api.pluggy.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**webhooks_create**](WebhookApi.md#webhooks_create) | **POST** /webhooks | Create
[**webhooks_delete**](WebhookApi.md#webhooks_delete) | **DELETE** /webhooks/{id} | Delete
[**webhooks_list**](WebhookApi.md#webhooks_list) | **GET** /webhooks | List
[**webhooks_retrieve**](WebhookApi.md#webhooks_retrieve) | **GET** /webhooks/{id} | Retrieve
[**webhooks_update**](WebhookApi.md#webhooks_update) | **PATCH** /webhooks/{id} | Update


# **webhooks_create**
> Webhook webhooks_create(create_webhook)

Create

Creates a webhook attached to the specific event and provides the notification url.

**Signature.** If your application has a webhook signing secret (generated, regenerated or removed by the team Owner in the Dashboard, under Applications → Configure → Webhooks), every delivery carries an `X-Pluggy-Signature: t=<unix timestamp in seconds>,v1=<lowercase hex>` header, set by Pluggy. `v1` is the HMAC-SHA256 of `<t>.<raw request body>`, keyed with the full secret (`whsec_` plus 64 hex characters, prefix included). To verify, compute it over the raw body before any JSON parsing, compare it to `v1` in constant time, and reject a `t` more than 5 minutes away from your clock; every attempt, retries included, is signed again with a fresh `t`. Applications without a secret receive deliveries without the header, as before. A change to the secret takes a few seconds to take effect: right after regenerating, a delivery can still be signed with the previous secret (accept both for a while), and right after removing it, a delivery already on its way can arrive unsigned. See [Webhook security](https://docs.pluggy.ai/docs/developer-tools/webhook-security).

Managing webhooks with an API key is opt-in: it is disabled by default and must be enabled for your team. Contact support if you want access, or manage webhooks in the Dashboard (Applications → Configure → Webhooks).

### Example

* Api Key Authentication (default):

```python
import pluggy_sdk
from pluggy_sdk.models.create_webhook import CreateWebhook
from pluggy_sdk.models.webhook import Webhook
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
    api_instance = pluggy_sdk.WebhookApi(api_client)
    create_webhook = pluggy_sdk.CreateWebhook() # CreateWebhook | Expects the following webhooks parameters: event: One of the event types that are supported. url: An https url that will receive the POST of the event. The host must be a publicly resolvable domain — IP literals, localhost, *.localhost, *.local, *.internal, and hostnames that resolve to a private/loopback/link-local/reserved range are rejected. headers: optional key-value pairs to send with the POST of the event.

    try:
        # Create
        api_response = api_instance.webhooks_create(create_webhook)
        print("The response of WebhookApi->webhooks_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WebhookApi->webhooks_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_webhook** | [**CreateWebhook**](CreateWebhook.md)| Expects the following webhooks parameters: event: One of the event types that are supported. url: An https url that will receive the POST of the event. The host must be a publicly resolvable domain — IP literals, localhost, *.localhost, *.local, *.internal, and hostnames that resolve to a private/loopback/link-local/reserved range are rejected. headers: optional key-value pairs to send with the POST of the event. | 

### Return type

[**Webhook**](Webhook.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created webhook |  -  |
**400** | Invalid parameters |  -  |
**403** | The feature is not enabled for this client |  -  |
**500** | Unexpected error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **webhooks_delete**
> ICountResponse webhooks_delete(id)

Delete

Deletes a webhook listener by its id

Managing webhooks with an API key is opt-in: it is disabled by default and must be enabled for your team. Contact support if you want access, or manage webhooks in the Dashboard (Applications → Configure → Webhooks).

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
    api_instance = pluggy_sdk.WebhookApi(api_client)
    id = UUID('d0e8a7f0-6d86-11ea-b77f-2e728ce88125') # UUID | webhook primary identifier

    try:
        # Delete
        api_response = api_instance.webhooks_delete(id)
        print("The response of WebhookApi->webhooks_delete:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WebhookApi->webhooks_delete: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **UUID**| webhook primary identifier | 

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
**200** | Webhook was deleted |  -  |
**404** | Webhook not found |  -  |
**403** | The feature is not enabled for this client |  -  |
**500** | Unexpected error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **webhooks_list**
> WebhooksList200Response webhooks_list(page_size=page_size, page=page)

List

Retrieves all Webhooks associated with your application.

Header values are only returned to teams with webhook API management enabled; otherwise each value is masked as `****`.

### Example

* Api Key Authentication (default):

```python
import pluggy_sdk
from pluggy_sdk.models.webhooks_list200_response import WebhooksList200Response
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
    api_instance = pluggy_sdk.WebhookApi(api_client)
    page_size = 50 # float | Page size for the paging request, default: 500. Maximum: 500 (optional)
    page = 1 # float | Page number for the paging request, default: 1 (optional)

    try:
        # List
        api_response = api_instance.webhooks_list(page_size=page_size, page=page)
        print("The response of WebhookApi->webhooks_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WebhookApi->webhooks_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page_size** | **float**| Page size for the paging request, default: 500. Maximum: 500 | [optional] 
 **page** | **float**| Page number for the paging request, default: 1 | [optional] 

### Return type

[**WebhooksList200Response**](WebhooksList200Response.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of Webhooks |  -  |
**500** | Unexpected error |  -  |
**204** | No content |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **webhooks_retrieve**
> Webhook webhooks_retrieve(id)

Retrieve

Retrieves a specific webhook.

Header values are only returned to teams with webhook API management enabled; otherwise each value is masked as `****`.

### Example

* Api Key Authentication (default):

```python
import pluggy_sdk
from pluggy_sdk.models.webhook import Webhook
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
    api_instance = pluggy_sdk.WebhookApi(api_client)
    id = 'd0e8a7f0-6d86-11ea-b77f-2e728ce88125' # str | webhook primary identifier

    try:
        # Retrieve
        api_response = api_instance.webhooks_retrieve(id)
        print("The response of WebhookApi->webhooks_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WebhookApi->webhooks_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| webhook primary identifier | 

### Return type

[**Webhook**](Webhook.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Retrieve a webhook. |  -  |
**404** | Webhook not found |  -  |
**500** | Unexpected error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **webhooks_update**
> Webhook webhooks_update(id, update_webhook)

Update

Updates a webhook event and/or url listener. Once updated all events that are triggered will replicate the updated logic

Managing webhooks with an API key is opt-in: it is disabled by default and must be enabled for your team. Contact support if you want access, or manage webhooks in the Dashboard (Applications → Configure → Webhooks).

### Example

* Api Key Authentication (default):

```python
import pluggy_sdk
from pluggy_sdk.models.update_webhook import UpdateWebhook
from pluggy_sdk.models.webhook import Webhook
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
    api_instance = pluggy_sdk.WebhookApi(api_client)
    id = UUID('d0e8a7f0-6d86-11ea-b77f-2e728ce88125') # UUID | webhook primary identifier
    update_webhook = pluggy_sdk.UpdateWebhook() # UpdateWebhook | All fields are optional. Send only the ones you want to change. event: One of the supported event types. url: An https url that will receive the POST of the event. headers: optional key-value pairs to send with the POST of the event. Send null to clear them. enabled: re-enable a webhook that was previously disabled (after repeated delivery failures or via internal cleanup).

    try:
        # Update
        api_response = api_instance.webhooks_update(id, update_webhook)
        print("The response of WebhookApi->webhooks_update:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WebhookApi->webhooks_update: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **UUID**| webhook primary identifier | 
 **update_webhook** | [**UpdateWebhook**](UpdateWebhook.md)| All fields are optional. Send only the ones you want to change. event: One of the supported event types. url: An https url that will receive the POST of the event. headers: optional key-value pairs to send with the POST of the event. Send null to clear them. enabled: re-enable a webhook that was previously disabled (after repeated delivery failures or via internal cleanup). | 

### Return type

[**Webhook**](Webhook.md)

### Authorization

[default](../README.md#default)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Update the webhook that was sent |  -  |
**400** | Invalid parameters |  -  |
**404** | Webhook not found |  -  |
**403** | The feature is not enabled for this client |  -  |
**500** | Unexpected error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

