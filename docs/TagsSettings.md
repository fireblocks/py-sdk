# TagsSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**auto_approve_protected_tags_on_vault_creation** | **bool** | Whether protected tags attached during vault account creation are automatically approved. Defaults to false, so protected tags still need approval. | 

## Example

```python
from fireblocks.models.tags_settings import TagsSettings

# TODO update the JSON string below
json = "{}"
# create an instance of TagsSettings from a JSON string
tags_settings_instance = TagsSettings.from_json(json)
# print the JSON string representation of the object
print(TagsSettings.to_json())

# convert the object into a dict
tags_settings_dict = tags_settings_instance.to_dict()
# create an instance of TagsSettings from a dict
tags_settings_from_dict = TagsSettings.from_dict(tags_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


