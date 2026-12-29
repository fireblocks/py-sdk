# LatestCosignerVersion

The newest version, with its installer. `null` when the cosigner is up to date (`upgradeAvailable` is `false`), but also when no newest version is known or the type of the cosigner is not known, so `null` on its own does not mean that the cosigner is up to date. It is still returned when `upgradeAvailable` is `null` because the version the cosigner runs is unknown or cannot be compared.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The newest version available for this type of cosigner | 
**installer** | [**CosignerVersionInstaller**](CosignerVersionInstaller.md) |  | 

## Example

```python
from fireblocks.models.latest_cosigner_version import LatestCosignerVersion

# TODO update the JSON string below
json = "{}"
# create an instance of LatestCosignerVersion from a JSON string
latest_cosigner_version_instance = LatestCosignerVersion.from_json(json)
# print the JSON string representation of the object
print(LatestCosignerVersion.to_json())

# convert the object into a dict
latest_cosigner_version_dict = latest_cosigner_version_instance.to_dict()
# create an instance of LatestCosignerVersion from a dict
latest_cosigner_version_from_dict = LatestCosignerVersion.from_dict(latest_cosigner_version_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


