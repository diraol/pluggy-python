# TermsAcceptance

Recorded T&C acceptance. Absent for consent records without versioned T&C evidence. This is session attribution, not proof of a verified human identity.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version** | **str** |  | 
**accepted_at** | **datetime** | Server timestamp when the item request carrying the accepted version was received. | 
**connect_token_id** | **UUID** |  | 
**client_id** | **UUID** |  | 
**products** | **List[str]** | Products requested for the Connect session when the user accepted these terms. | 

## Example

```python
from pluggy_sdk.models.terms_acceptance import TermsAcceptance

# TODO update the JSON string below
json = "{}"
# create an instance of TermsAcceptance from a JSON string
terms_acceptance_instance = TermsAcceptance.from_json(json)
# print the JSON string representation of the object
print(TermsAcceptance.to_json())

# convert the object into a dict
terms_acceptance_dict = terms_acceptance_instance.to_dict()
# create an instance of TermsAcceptance from a dict
terms_acceptance_from_dict = TermsAcceptance.from_dict(terms_acceptance_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


