# PolicyReview


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | **str** | The state of the policy review. | 
**set_reason** | **str** | The policy engine&#39;s reason when the bulk transfer was blocked without a rule; absent otherwise. | [optional] 
**reviewed_batches** | **int** | Number of batches reviewed so far. | 
**total_batches** | **int** | Total number of batches to review. | 

## Example

```python
from fireblocks.models.policy_review import PolicyReview

# TODO update the JSON string below
json = "{}"
# create an instance of PolicyReview from a JSON string
policy_review_instance = PolicyReview.from_json(json)
# print the JSON string representation of the object
print(PolicyReview.to_json())

# convert the object into a dict
policy_review_dict = policy_review_instance.to_dict()
# create an instance of PolicyReview from a dict
policy_review_from_dict = PolicyReview.from_dict(policy_review_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


