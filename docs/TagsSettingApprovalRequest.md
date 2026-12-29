# TagsSettingApprovalRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**approval_request_id** | **str** | ID of the configuration change approval request that was triggered. The setting changes only after the quorum approves it. | 

## Example

```python
from fireblocks.models.tags_setting_approval_request import TagsSettingApprovalRequest

# TODO update the JSON string below
json = "{}"
# create an instance of TagsSettingApprovalRequest from a JSON string
tags_setting_approval_request_instance = TagsSettingApprovalRequest.from_json(json)
# print the JSON string representation of the object
print(TagsSettingApprovalRequest.to_json())

# convert the object into a dict
tags_setting_approval_request_dict = tags_setting_approval_request_instance.to_dict()
# create an instance of TagsSettingApprovalRequest from a dict
tags_setting_approval_request_from_dict = TagsSettingApprovalRequest.from_dict(tags_setting_approval_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


