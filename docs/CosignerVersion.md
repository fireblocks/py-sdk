# CosignerVersion


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cosigner_id** | **UUID** | The unique identifier of the cosigner | 
**cosigner_type** | **str** | The type of the cosigner, or &#x60;null&#x60; if it is not known | 
**current** | [**CurrentCosignerVersion**](CurrentCosignerVersion.md) |  | 
**upgrade_available** | **bool** | Whether a newer version exists: &#x60;true&#x60;, &#x60;false&#x60; (the cosigner is up to date), or &#x60;null&#x60; when it cannot be told. It is &#x60;null&#x60;, never &#x60;false&#x60;, when the version the cosigner runs is not known, when no newest version is known for its type (or its type is not known), or when the two version names cannot be compared. | 
**latest** | [**LatestCosignerVersion**](LatestCosignerVersion.md) |  | 

## Example

```python
from fireblocks.models.cosigner_version import CosignerVersion

# TODO update the JSON string below
json = "{}"
# create an instance of CosignerVersion from a JSON string
cosigner_version_instance = CosignerVersion.from_json(json)
# print the JSON string representation of the object
print(CosignerVersion.to_json())

# convert the object into a dict
cosigner_version_dict = cosigner_version_instance.to_dict()
# create an instance of CosignerVersion from a dict
cosigner_version_from_dict = CosignerVersion.from_dict(cosigner_version_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


