# ConnectTokenOptions

Options for a Connect session

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_user_id** | **str** | Client&#39;s external identifier for the user, it can be a ID, UUID or even an email. This is free for clients to use. | [optional] 
**webhook_url** | **str** | Url to be notified of this specific item changes | [optional] 
**oauth_redirect_uri** | **str** | Url to redirect the user after the connect flow | [optional] 
**avoid_duplicates** | **bool** | Avoids creating a new item if there is already one with the same credentials | [optional] 
**products** | **List[str]** | Products requested for this Connect session. Include SCR to request the SCR authorization supplement; SCR requires application eligibility. Omitting products, or a list without SCR, does not request SCR terms. Data products remain the fallback for item collection when the item request omits products. | [optional] 

## Example

```python
from pluggy_sdk.models.connect_token_options import ConnectTokenOptions

# TODO update the JSON string below
json = "{}"
# create an instance of ConnectTokenOptions from a JSON string
connect_token_options_instance = ConnectTokenOptions.from_json(json)
# print the JSON string representation of the object
print(ConnectTokenOptions.to_json())

# convert the object into a dict
connect_token_options_dict = connect_token_options_instance.to_dict()
# create an instance of ConnectTokenOptions from a dict
connect_token_options_from_dict = ConnectTokenOptions.from_dict(connect_token_options_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


