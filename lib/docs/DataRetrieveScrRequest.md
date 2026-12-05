# DataRetrieveScrRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**document** | **str** | CPF or CNPJ to consult. Punctuation is ignored; alphanumeric CNPJs are accepted. | 
**var_from** | **str** | First base date to consult, as YYYYMM. Defaults to 3 base dates before &#x60;to&#x60; | [optional] 
**to** | **str** | Last base date to consult, as YYYYMM. Defaults to 2 months before the current one | [optional] 

## Example

```python
from pluggy_sdk.models.data_retrieve_scr_request import DataRetrieveScrRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DataRetrieveScrRequest from a JSON string
data_retrieve_scr_request_instance = DataRetrieveScrRequest.from_json(json)
# print the JSON string representation of the object
print(DataRetrieveScrRequest.to_json())

# convert the object into a dict
data_retrieve_scr_request_dict = data_retrieve_scr_request_instance.to_dict()
# create an instance of DataRetrieveScrRequest from a dict
data_retrieve_scr_request_from_dict = DataRetrieveScrRequest.from_dict(data_retrieve_scr_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


