# ConsentTermsDocument


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version** | **str** |  | 
**terms_and_conditions** | **str** | Immutable sanitized HTML presented for acceptance. | 
**privacy_policy** | **str** | Immutable sanitized privacy policy HTML presented with the T&amp;C. | 
**includes_scr** | **bool** |  | 

## Example

```python
from pluggy_sdk.models.consent_terms_document import ConsentTermsDocument

# TODO update the JSON string below
json = "{}"
# create an instance of ConsentTermsDocument from a JSON string
consent_terms_document_instance = ConsentTermsDocument.from_json(json)
# print the JSON string representation of the object
print(ConsentTermsDocument.to_json())

# convert the object into a dict
consent_terms_document_dict = consent_terms_document_instance.to_dict()
# create an instance of ConsentTermsDocument from a dict
consent_terms_document_from_dict = ConsentTermsDocument.from_dict(consent_terms_document_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


