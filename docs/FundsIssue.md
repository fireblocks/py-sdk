# FundsIssue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_id** | **str** | The ID of the source the issue relates to. | 
**asset_id** | **str** | The ID of the asset the issue relates to. | 
**code** | **str** | Code identifying the issue. | 

## Example

```python
from fireblocks.models.funds_issue import FundsIssue

# TODO update the JSON string below
json = "{}"
# create an instance of FundsIssue from a JSON string
funds_issue_instance = FundsIssue.from_json(json)
# print the JSON string representation of the object
print(FundsIssue.to_json())

# convert the object into a dict
funds_issue_dict = funds_issue_instance.to_dict()
# create an instance of FundsIssue from a dict
funds_issue_from_dict = FundsIssue.from_dict(funds_issue_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


