# AutoApproveProtectedTagsOnVaultCreation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** | Whether protected tags attached during vault account creation are approved automatically | 

## Example

```python
from fireblocks.models.auto_approve_protected_tags_on_vault_creation import AutoApproveProtectedTagsOnVaultCreation

# TODO update the JSON string below
json = "{}"
# create an instance of AutoApproveProtectedTagsOnVaultCreation from a JSON string
auto_approve_protected_tags_on_vault_creation_instance = AutoApproveProtectedTagsOnVaultCreation.from_json(json)
# print the JSON string representation of the object
print(AutoApproveProtectedTagsOnVaultCreation.to_json())

# convert the object into a dict
auto_approve_protected_tags_on_vault_creation_dict = auto_approve_protected_tags_on_vault_creation_instance.to_dict()
# create an instance of AutoApproveProtectedTagsOnVaultCreation from a dict
auto_approve_protected_tags_on_vault_creation_from_dict = AutoApproveProtectedTagsOnVaultCreation.from_dict(auto_approve_protected_tags_on_vault_creation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


