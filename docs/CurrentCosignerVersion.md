# CurrentCosignerVersion

The version the cosigner runs, or `null` if it is not known

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The version the cosigner runs. For recent versions this is the release date, for example &#x60;2026.09.16&#x60;; older versions are plain version numbers, for example &#x60;3.7.1&#x60;. | 

## Example

```python
from fireblocks.models.current_cosigner_version import CurrentCosignerVersion

# TODO update the JSON string below
json = "{}"
# create an instance of CurrentCosignerVersion from a JSON string
current_cosigner_version_instance = CurrentCosignerVersion.from_json(json)
# print the JSON string representation of the object
print(CurrentCosignerVersion.to_json())

# convert the object into a dict
current_cosigner_version_dict = current_cosigner_version_instance.to_dict()
# create an instance of CurrentCosignerVersion from a dict
current_cosigner_version_from_dict = CurrentCosignerVersion.from_dict(current_cosigner_version_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


