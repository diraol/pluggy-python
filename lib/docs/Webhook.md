# Webhook

A webhook subscription. Each delivery is an HTTP POST of the event to `url`, with the custom `headers` and, when the application has a webhook signing secret, the `X-Pluggy-Signature` header (see [Webhook security](https://docs.pluggy.ai/docs/developer-tools/webhook-security)).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | UUID identifier for the entity | 
**url** | **str** | Url to be notified of item changes | 
**event** | [**WebhookEventType**](WebhookEventType.md) |  | 
**disabled_at** | **datetime** | Date when the webhook was disabled | [optional] 
**created_at** | **datetime** | Date when it was created | [optional] 
**updated_at** | **datetime** | Date of the last update | [optional] 
**headers** | **Dict[str, str]** | Custom headers sent with each webhook delivery. Always present; an empty object when none are configured. A header named &#x60;X-Pluggy-Signature&#x60; here does not set or override the signature header Pluggy adds. Header values are only returned to teams with webhook API management enabled; otherwise each value is masked as &#x60;****&#x60;. | 

## Example

```python
from pluggy_sdk.models.webhook import Webhook

# TODO update the JSON string below
json = "{}"
# create an instance of Webhook from a JSON string
webhook_instance = Webhook.from_json(json)
# print the JSON string representation of the object
print(Webhook.to_json())

# convert the object into a dict
webhook_dict = webhook_instance.to_dict()
# create an instance of Webhook from a dict
webhook_from_dict = Webhook.from_dict(webhook_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


